## aui-perf nightly record

_1 points · 2026-12-21T12:05:49.871Z to 2026-12-21T12:05:49.871Z · latest runner: Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz · Node v26.15.1_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 778.83µs |  |  | 778.83µs | 778.83µs | 1 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.162ms |  |  | 1.162ms | 1.162ms | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 23.97µs |  |  | 23.97µs | 23.97µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 235.12µs |  |  | 235.12µs | 235.12µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 3.693ms |  |  | 3.693ms | 3.693ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 105.52µs |  |  | 105.52µs | 105.52µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 935.82µs |  |  | 935.82µs | 935.82µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 3.807ms |  |  | 3.807ms | 3.807ms | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.12µs |  |  | 9.12µs | 9.12µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 74.00µs |  |  | 74.00µs | 74.00µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 292.05µs |  |  | 292.05µs | 292.05µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 135.60µs |  |  | 135.60µs | 135.60µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 75.15µs |  |  | 75.15µs | 75.15µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 71.19µs |  |  | 71.19µs | 71.19µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 343.06µs |  |  | 343.06µs | 343.06µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 72.91µs |  |  | 72.91µs | 72.91µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 791.35µs |  |  | 791.35µs | 791.35µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 11.37µs |  |  | 11.37µs | 11.37µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 85.24µs |  |  | 85.24µs | 85.24µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 685.02µs |  |  | 685.02µs | 685.02µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.518ms |  |  | 5.518ms | 5.518ms | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 21.557ms |  |  | 21.557ms | 21.557ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.257ms |  |  | 3.257ms | 3.257ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 95.555ms |  |  | 95.555ms | 95.555ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 15.961ms |  |  | 15.961ms | 15.961ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 271.66µs |  |  | 271.66µs | 271.66µs | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.641ms |  |  | 2.641ms | 2.641ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 10.516ms |  |  | 10.516ms | 10.516ms | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 323.02µs |  |  | 323.02µs | 323.02µs | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 3.914ms |  |  | 3.914ms | 3.914ms | 1 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 76.49µs |  |  | 76.49µs | 76.49µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 774.71µs |  |  | 774.71µs | 774.71µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 4.307ms |  |  | 4.307ms | 4.307ms | 1 |
| external-message-conversion › core: external message tool results › 100 matches | 119.21µs |  |  | 119.21µs | 119.21µs | 1 |
| external-message-conversion › core: external message tool results › 1000 matches | 1.246ms |  |  | 1.246ms | 1.246ms | 1 |
| external-message-conversion › core: external message tool results › 5000 matches | 6.994ms |  |  | 6.994ms | 6.994ms | 1 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 68.86µs |  |  | 68.86µs | 68.86µs | 1 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 698.66µs |  |  | 698.66µs | 698.66µs | 1 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 3.732ms |  |  | 3.732ms | 3.732ms | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.27µs |  |  | 0.27µs | 0.27µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.48µs |  |  | 0.48µs | 0.48µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.58µs |  |  | 2.58µs | 2.58µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 1.05µs |  |  | 1.05µs | 1.05µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 6.51µs |  |  | 6.51µs | 6.51µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 60.22µs |  |  | 60.22µs | 60.22µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 152.09µs |  |  | 152.09µs | 152.09µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 944.47µs |  |  | 944.47µs | 944.47µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 quoted display openers closed after the quote | 714.91µs |  |  | 714.91µs | 714.91µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 unclosed display opener lines | 253.95µs |  |  | 253.95µs | 253.95µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.959ms |  |  | 1.959ms | 1.959ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 186.44µs |  |  | 186.44µs | 186.44µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.589ms |  |  | 2.589ms | 2.589ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 unclosed inline openers on one line | 436.86µs |  |  | 436.86µs | 436.86µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 409.36µs |  |  | 409.36µs | 409.36µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 518.00µs |  |  | 518.00µs | 518.00µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 quoted display openers closed after the quote | 4.438ms |  |  | 4.438ms | 4.438ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 unclosed display opener lines | 1.360ms |  |  | 1.360ms | 1.360ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.392ms |  |  | 7.392ms | 7.392ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 798.11µs |  |  | 798.11µs | 798.11µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 23.819ms |  |  | 23.819ms | 23.819ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 unclosed inline openers on one line | 1.211ms |  |  | 1.211ms | 1.211ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.997ms |  |  | 3.997ms | 3.997ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.594ms |  |  | 2.594ms | 2.594ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.403ms |  |  | 3.403ms | 3.403ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.598ms |  |  | 3.598ms | 3.598ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.274ms |  |  | 21.274ms | 21.274ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.320ms |  |  | 22.320ms | 22.320ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.773ms |  |  | 1.773ms | 1.773ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.602ms |  |  | 3.602ms | 3.602ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 11.367ms |  |  | 11.367ms | 11.367ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.985ms |  |  | 1.985ms | 1.985ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 3.229ms |  |  | 3.229ms | 3.229ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 9.842ms |  |  | 9.842ms | 9.842ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 348.98µs |  |  | 348.98µs | 348.98µs | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.981ms |  |  | 2.981ms | 2.981ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 344.436ms |  |  | 344.436ms | 344.436ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 13.336ms |  |  | 13.336ms | 13.336ms | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.47µs |  |  | 2.47µs | 2.47µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 11.93µs |  |  | 11.93µs | 11.93µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 53.31µs |  |  | 53.31µs | 53.31µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.01µs |  |  | 6.01µs | 6.01µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 26.46µs |  |  | 26.46µs | 26.46µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 58.21µs |  |  | 58.21µs | 58.21µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 347.04µs |  |  | 347.04µs | 347.04µs | 1 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 100 selectors | 132.72µs |  |  | 132.72µs | 132.72µs | 1 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 1000 selectors | 404.90µs |  |  | 404.90µs | 404.90µs | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.170ms |  |  | 7.170ms | 7.170ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 43.750ms |  |  | 43.750ms | 43.750ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 437.986ms |  |  | 437.986ms | 437.986ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 660.69µs |  |  | 660.69µs | 660.69µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 906.95µs |  |  | 906.95µs | 906.95µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.554ms |  |  | 3.554ms | 3.554ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 624.44µs |  |  | 624.44µs | 624.44µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.748ms |  |  | 1.748ms | 1.748ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 16.708ms |  |  | 16.708ms | 16.708ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 636.10µs |  |  | 636.10µs | 636.10µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.208ms |  |  | 1.208ms | 1.208ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 12.424ms |  |  | 12.424ms | 12.424ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 325.86µs |  |  | 325.86µs | 325.86µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 484.41µs |  |  | 484.41µs | 484.41µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.915ms |  |  | 2.915ms | 2.915ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 30.56µs |  |  | 30.56µs | 30.56µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 45.99µs |  |  | 45.99µs | 45.99µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 323.32µs |  |  | 323.32µs | 323.32µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 792.62µs |  |  | 792.62µs | 792.62µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.273ms |  |  | 1.273ms | 1.273ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 11.990ms |  |  | 11.990ms | 11.990ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 144.88µs |  |  | 144.88µs | 144.88µs | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.283ms |  |  | 1.283ms | 1.283ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 650.72µs |  |  | 650.72µs | 650.72µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 276.41µs |  |  | 276.41µs | 276.41µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.477ms |  |  | 2.477ms | 2.477ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.232ms |  |  | 1.232ms | 1.232ms | 1 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 336.18µs |  |  | 336.18µs | 336.18µs | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 21.052ms |  |  | 21.052ms | 21.052ms | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 522.452ms |  |  | 522.452ms | 522.452ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 208.06µs |  |  | 208.06µs | 208.06µs | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.719ms |  |  | 1.719ms | 1.719ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 872.55µs |  |  | 872.55µs | 872.55µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 204.82µs |  |  | 204.82µs | 204.82µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 991.12µs |  |  | 991.12µs | 991.12µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 232.82µs |  |  | 232.82µs | 232.82µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.072ms |  |  | 1.072ms | 1.072ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.919ms |  |  | 3.919ms | 3.919ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.819ms |  |  | 3.819ms | 3.819ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.762ms |  |  | 3.762ms | 3.762ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 4.167ms |  |  | 4.167ms | 4.167ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.544ms |  |  | 2.544ms | 2.544ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.575ms |  |  | 3.575ms | 3.575ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.579ms |  |  | 3.579ms | 3.579ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 307.96µs |  |  | 307.96µs | 307.96µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 119.60µs |  |  | 119.60µs | 119.60µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.867ms |  |  | 1.867ms | 1.867ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.716ms |  |  | 2.716ms | 2.716ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 3.354ms |  |  | 3.354ms | 3.354ms | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 68.00µs |  |  | 68.00µs | 68.00µs | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 67.26µs |  |  | 67.26µs | 67.26µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 164.97µs |  |  | 164.97µs | 164.97µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.713ms |  |  | 1.713ms | 1.713ms | 1 |

informational; points come from different runners of the same class, so read trends, not single deltas.
