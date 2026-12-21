# Change Log

This file documents all significant changes made to the Ballerina `ai.google.gemini` package across releases.

## [Un-released]

### Added
- OAuth 2.0 authentication. The `apiKey` parameter of `ModelProvider` and `EmbeddingProvider` also accepts an
  `OAuth2RefreshConfig` (a refresh token that the HTTP client exchanges for access tokens and refreshes, with an
  optional quota project sent in `x-goog-user-project`) or a `BearerTokenConfig` (an access token that is not
  refreshed, with the same optional quota project). A `string` is still an API key, sent in `x-goog-api-key`.
- `GEMINI_3_8_FLASH` and `GEMINI_4_ARGON` models. `GEMINI_3_8_FLASH` is now the recommended default.
- Optional `thinkingLevel` (`LOW`, `MEDIUM`, `HIGH`) on `ModelProvider`, sent as
  `generationConfig.thinkingConfig.thinkingLevel` from both `chat` and `generate`.
- A warning logged when `temperature` is set on `GEMINI_3_8_FLASH` or `GEMINI_4_ARGON`, which
  deprecate it in favour of `thinkingLevel`.
- Streaming support, implementing the `chatAsStream` and `generateAsStream` methods that
  `ai:ModelProvider` requires from `ballerina/ai` 1.20.0.
  - `chatAsStream` streams `ai:ChatMessageChunk` values over Gemini's
    `:streamGenerateContent?alt=sse` endpoint: answer text, reasoning, tool calls and a final
    chunk carrying the finish reason.
  - `generateAsStream` streams the answer as text fragments. Its prompt may carry images, PDFs
    and `ai:FileId` insertions, as with `generate`. When the model stops at its token limit or
    its content filter, the stream ends with an `ai:LlmInvalidGenerationError` after the text
    received so far.
  - Gemini's `STOP` is reported as `tool_calls` when the answer contains tool calls,
    `MAX_TOKENS` as `length`, safety and policy reasons as `content_filter`, and any other
    reason as `other`.
  - Thought signatures are kept on streamed tool calls, so the turn can be replayed on
    Gemini 3 models.
  - A stream that ends before Gemini signals the end of its answer ends with an
    `ai:LlmConnectionError`. An error Gemini reports mid-stream, a blocked prompt and an
    unparseable frame end the stream with an `ai:Error`. An answer that finishes with no text
    and no tool call ends the stream with an `ai:LlmInvalidResponseError`, as `chat` fails.
  - Streamed calls are traced like `chat` and `generate`. The span is opened and closed on a
    separate strand, so the caller's current span does not change.

### Deprecated
- `GEMINI_2_5_PRO`, `GEMINI_2_5_FLASH` and `GEMINI_2_5_FLASH_LITE`. Google retired these models on
  2026-10-16, so requests to them fail. They will be removed in the next major release.

## [1.0.0] - 2026-11-04

### Added
- Initial implementation of the Gemini connector for the `ballerina/ai` framework.
  - `ModelProvider` — `chat` and structured `generate` backed by Gemini's `:generateContent` REST API.
  - `EmbeddingProvider` — `embed` and `batchEmbed` backed by `:embedContent` / `:batchEmbedContents`.
  - Native function calling (tool use) and structured output through Gemini's standard-JSON-Schema
    fields (`parametersJsonSchema` / `responseJsonSchema`), which accept `$ref`, `$defs`,
    `additionalProperties` and `prefixItems` without modification.
  - Gemini 3 thought signatures preserved across tool-call round trips, including parallel calls,
    which the API requires when a model turn is replayed in the conversation history.
  - Multimodal input through `generate` — images, PDFs, and Gemini File API references.
  - API-key authentication via the `x-goog-api-key` header.

