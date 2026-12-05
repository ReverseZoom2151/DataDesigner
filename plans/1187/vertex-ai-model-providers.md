# Plan: Call Claude and Gemini on Vertex AI

Researchers need a long-running dataset job to call both Vertex-hosted model families
through Data Designer and keep its existing admission, retry, and token accounting
behavior. [Issue #1187](https://github.com/NVIDIA-NeMo/DataDesigner/issues/1187)
tracks these requirements from the [MindEval integration](https://github.com/NVIDIA-NeMo/DataDesigner/issues/1033).

## Current behavior

- [`create_model_client`](../../packages/data-designer-engine/src/data_designer/engine/models/clients/factory.py#L72)
  resolves a provider's API key once and dispatches to the OpenAI or Anthropic
  adapter. A Google access token supplied as that key eventually expires.
- [`AnthropicClient`](../../packages/data-designer-engine/src/data_designer/engine/models/clients/adapters/anthropic.py#L130)
  posts to a Messages endpoint, sends the model in the body, and expects API-key
  authentication. Vertex selects the Claude model in the URL and requires the
  Vertex version field in the JSON body.

## Proposed configuration

Add two explicit values for `ModelProvider.provider_type`: `vertex-anthropic`
and `vertex-openai`. Keep the existing provider name, endpoint, and
`ModelConfig.model` fields. The endpoint for both types is the Vertex project
and location root, for example
`https://us-central1-aiplatform.googleapis.com/v1/projects/my-project/locations/us-central1`.
The model ID is the Vertex Claude publisher model ID (including its revision)
or the Google model name accepted by the OpenAI-compatible endpoint.

Choose the wire protocol in the provider configuration so that routing is
independent of how a researcher names a model alias. Select Google Application
Default Credentials (ADC) explicitly through these provider types. Validate
that the endpoint uses HTTPS on a supported Google Vertex service host before
attaching credentials. Reject an API key or a caller-supplied authorization
header for these types. Existing `openai` and `anthropic` configurations keep
their current authentication behavior.

## Engine changes

1. Reuse Google's credential discovery and refresh logic with the
   `cloud-platform` scope. Load the Google auth dependency only when a Vertex
   provider is selected. Cache the credential for the lifetime of the client
   and obtain authorization immediately before sending a request. Concurrent
   callers share an in-flight refresh. Run blocking credential discovery and
   refresh off the event loop in async mode. Surface refresh failures as a
   provider authentication error without including tokens or credentials.
2. Reuse the Anthropic Messages translation and response normalization.
   Send a POST to `{endpoint}/publishers/anthropic/models/{model}:rawPredict`
   with `anthropic_version: vertex-2023-10-16` in the body. Remove the
   translated body’s `model` field, preserve message content blocks and tool
   definitions, and authenticate with the ADC bearer token. Treat the model
   ID as one path segment. [Claude on Vertex](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/use-claude)
3. Use the existing OpenAI-compatible Chat Completions translation for Gemini
   at `{endpoint}/endpoints/openapi/chat/completions`. Use the same credential
   lifecycle as Claude. Advertise the text-generation operations covered by
   this plan. Additional endpoint capabilities require their own verification.
   [OpenAI compatibility on Vertex](https://cloud.google.com/vertex-ai/generative-ai/docs/start/openai)
4. Route both clients through the existing request executor and usage
   normalization. Keep one owner for inference retries so that a transport
   retry and an executor retry cannot multiply calls. Use Google's auth
   library with the existing HTTP adapters to retain these semantics. Adding
   a second inference SDK would also require reconciling its retry and
   response handling with the engine.

## Delivery and acceptance

- Land provider configuration, ADC handling, and mocked credential lifecycle
  coverage together. Test fresh, near-expiry, and failed refreshes, concurrent
  requests in sync and async modes, reserved authorization headers and invalid
  endpoints. Check that unrelated providers work without Google dependencies.
- Add both routes with mock HTTP transports. Assert the exact URL, headers,
  model placement and request bodies. Check that tool calls and input/output
  token counts survive normalization. Return a retryable failure then a
  success and verify the configured attempt count and one successful usage
  record. Run existing OpenAI and Anthropic adapter tests as regression checks.
- Add provider examples to the [model provider guide](../../fern/versions/latest/pages/concepts/models/model-providers.mdx).
  Qualify both model families on an authorized Vertex project with enabled
  models, compare recorded token counts with the provider responses, and run a
  second generation after a credential refresh. Keep live qualification
  separate from deterministic CI and record which regions and routes were tested.

## Questions for review

- Are the proposed provider names and project/location endpoint compatible with
  the team's intended public configuration? A separate auth field would allow
  other OpenAI-compatible endpoints to reuse ADC but broadens the public API.
- Which regional or global endpoints should qualify for the first release? Use
  an enabled project and one available model in each family to establish the
  initial support matrix.
