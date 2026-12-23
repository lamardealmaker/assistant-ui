## aui-perf nightly record

_3 points · 2026-12-21T12:05:49.871Z to 2026-12-23T11:43:41.924Z · latest runner: AMD EPYC 9V45 96-Core Processor · Node v26.15.1_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 405.96µs |  |  | 405.96µs | 778.83µs | 3 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 667.48µs |  |  | 667.48µs | 1.162ms | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 14.10µs |  |  | 12.46µs | 23.97µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 159.16µs |  |  | 127.80µs | 235.12µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 2.437ms |  |  | 1.963ms | 3.693ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 65.15µs |  |  | 54.86µs | 105.52µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 596.90µs |  |  | 492.25µs | 935.82µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 2.368ms |  |  | 1.947ms | 3.807ms | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 4.98µs |  |  | 4.98µs | 9.12µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 40.65µs |  |  | 40.65µs | 74.00µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 154.35µs |  |  | 154.35µs | 292.05µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 54.44µs |  |  | 54.44µs | 135.60µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 28.24µs |  |  | 28.24µs | 75.15µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.33µs |  |  | 31.33µs | 71.19µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 162.45µs |  |  | 162.45µs | 343.06µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 43.43µs |  |  | 43.43µs | 72.91µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 463.51µs |  |  | 463.51µs | 791.35µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 5.92µs |  |  | 5.92µs | 11.37µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 49.10µs |  |  | 49.10µs | 85.24µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 355.70µs |  |  | 355.70µs | 685.02µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.177ms |  |  | 3.177ms | 5.518ms | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 12.419ms |  |  | 12.419ms | 21.557ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 1.599ms |  |  | 1.599ms | 3.257ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 61.644ms |  |  | 50.879ms | 95.555ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 9.178ms |  |  | 9.178ms | 15.961ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 152.42µs |  |  | 142.49µs | 271.66µs | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.466ms |  |  | 1.315ms | 2.641ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 5.755ms |  |  | 5.158ms | 10.516ms | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 164.79µs |  |  | 164.79µs | 323.02µs | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.277ms |  |  | 1.277ms | 3.914ms | 3 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 39.17µs |  |  | 39.17µs | 76.49µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 405.86µs |  |  | 405.86µs | 774.71µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.196ms |  |  | 2.196ms | 4.307ms | 3 |
| external-message-conversion › core: external message tool results › 100 matches | 59.74µs |  |  | 59.74µs | 119.21µs | 3 |
| external-message-conversion › core: external message tool results › 1000 matches | 628.35µs |  |  | 628.35µs | 1.246ms | 3 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.241ms |  |  | 3.241ms | 6.994ms | 3 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 32.35µs |  |  | 32.35µs | 68.86µs | 3 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 309.76µs |  |  | 309.76µs | 698.66µs | 3 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.650ms |  |  | 1.650ms | 3.732ms | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.16µs |  |  | 0.16µs | 0.27µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.26µs |  |  | 0.26µs | 0.48µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.52µs |  |  | 1.52µs | 2.58µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.60µs |  |  | 0.56µs | 1.05µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.33µs |  |  | 3.33µs | 6.51µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 32.34µs |  |  | 32.34µs | 60.22µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 91.88µs |  |  | 91.88µs | 152.09µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 490.95µs |  |  | 490.95µs | 944.47µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 quoted display openers closed after the quote | 293.28µs |  |  | 293.28µs | 714.91µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 unclosed display opener lines | 132.38µs |  |  | 132.38µs | 253.95µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 931.44µs |  |  | 931.44µs | 1.959ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 102.77µs |  |  | 102.77µs | 186.44µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 1.418ms |  |  | 1.418ms | 2.589ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 unclosed inline openers on one line | 160.07µs |  |  | 160.07µs | 436.86µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 222.94µs |  |  | 222.94µs | 409.36µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 281.91µs |  |  | 281.91µs | 518.00µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 quoted display openers closed after the quote | 1.907ms |  |  | 1.907ms | 4.438ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 unclosed display opener lines | 714.68µs |  |  | 714.68µs | 1.360ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 3.569ms |  |  | 3.569ms | 7.392ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 473.89µs |  |  | 463.69µs | 798.11µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 10.960ms |  |  | 10.960ms | 23.819ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 unclosed inline openers on one line | 680.36µs |  |  | 680.36µs | 1.211ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 1.817ms |  |  | 1.817ms | 3.997ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.334ms |  |  | 1.334ms | 2.594ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.643ms |  |  | 1.643ms | 3.403ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 1.723ms |  |  | 1.723ms | 3.598ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 11.437ms |  |  | 11.437ms | 21.274ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 12.764ms |  |  | 12.764ms | 22.320ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 960.17µs |  |  | 960.17µs | 1.773ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.608ms |  |  | 1.608ms | 3.602ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.295ms |  |  | 6.295ms | 11.367ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.485ms |  |  | 1.485ms | 1.985ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.590ms |  |  | 1.590ms | 3.229ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.824ms |  |  | 3.824ms | 9.842ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 180.15µs |  |  | 175.94µs | 348.98µs | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.517ms |  |  | 1.517ms | 2.981ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 168.157ms |  |  | 168.157ms | 344.436ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.632ms |  |  | 7.434ms | 13.336ms | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.31µs |  |  | 1.20µs | 2.47µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 6.17µs |  |  | 5.42µs | 11.93µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 19.48µs |  |  | 19.48µs | 53.31µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.82µs |  |  | 4.71µs | 6.01µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 14.25µs |  |  | 14.25µs | 26.46µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 43.61µs |  |  | 43.61µs | 58.21µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 177.19µs |  |  | 177.19µs | 347.04µs | 3 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 100 selectors | 46.25µs |  |  | 46.25µs | 132.72µs | 3 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 1000 selectors | 193.58µs |  |  | 193.58µs | 404.90µs | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 3.760ms |  |  | 3.760ms | 7.170ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 26.579ms |  |  | 22.986ms | 43.750ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 359.894ms |  |  | 312.426ms | 437.986ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 241.65µs |  |  | 241.65µs | 660.69µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 343.52µs |  |  | 343.52µs | 906.95µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 1.470ms |  |  | 1.470ms | 3.554ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 253.38µs |  |  | 253.38µs | 624.44µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 708.52µs |  |  | 708.52µs | 1.748ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.533ms |  |  | 7.533ms | 16.708ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 300.42µs |  |  | 300.42µs | 636.10µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 475.89µs |  |  | 475.89µs | 1.208ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 4.316ms |  |  | 4.316ms | 12.424ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 125.45µs |  |  | 125.45µs | 325.86µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 166.79µs |  |  | 166.79µs | 484.41µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 922.15µs |  |  | 922.15µs | 2.915ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 12.42µs |  |  | 12.42µs | 30.56µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 21.57µs |  |  | 21.57µs | 45.99µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 130.17µs |  |  | 130.17µs | 323.32µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 356.90µs |  |  | 356.90µs | 792.62µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 541.51µs |  |  | 541.51µs | 1.273ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 3.867ms |  |  | 3.867ms | 11.990ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 82.31µs |  |  | 81.53µs | 144.88µs | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 750.83µs |  |  | 727.45µs | 1.283ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 377.08µs |  |  | 363.27µs | 650.72µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 156.45µs |  |  | 150.08µs | 276.41µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.398ms |  |  | 1.356ms | 2.477ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 716.12µs |  |  | 682.99µs | 1.232ms | 3 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 181.22µs |  |  | 181.22µs | 336.18µs | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 11.455ms |  |  | 11.455ms | 21.052ms | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 297.678ms |  |  | 278.583ms | 522.452ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 116.32µs |  |  | 107.22µs | 208.06µs | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 973.46µs |  |  | 899.11µs | 1.719ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 505.02µs |  |  | 464.69µs | 872.55µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 110.19µs |  |  | 110.19µs | 204.82µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 533.24µs |  |  | 533.24µs | 991.12µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 123.16µs |  |  | 123.16µs | 232.82µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 580.16µs |  |  | 580.16µs | 1.072ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 1.995ms |  |  | 1.995ms | 3.919ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 1.995ms |  |  | 1.995ms | 3.819ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 1.983ms |  |  | 1.983ms | 3.762ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 1.856ms |  |  | 1.856ms | 4.167ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.187ms |  |  | 1.187ms | 2.544ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 1.853ms |  |  | 1.853ms | 3.575ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 1.798ms |  |  | 1.798ms | 3.579ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 153.53µs |  |  | 153.53µs | 307.96µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 81.87µs |  |  | 81.87µs | 119.60µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 963.18µs |  |  | 963.18µs | 1.867ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.393ms |  |  | 1.393ms | 2.716ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.667ms |  |  | 1.667ms | 3.354ms | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 37.82µs |  |  | 37.82µs | 68.00µs | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 40.40µs |  |  | 40.40µs | 67.26µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 89.31µs |  |  | 89.31µs | 164.97µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 832.66µs |  |  | 832.66µs | 1.713ms | 3 |

informational; points come from different runners of the same class, so read trends, not single deltas.
