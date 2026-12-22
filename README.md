## aui-perf nightly record

_2 points · 2026-12-21T12:05:49.871Z to 2026-12-22T11:52:21.300Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.15.1_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 463.64µs |  |  | 463.64µs | 778.83µs | 2 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 721.40µs |  |  | 721.40µs | 1.162ms | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 12.46µs |  |  | 12.46µs | 23.97µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 127.80µs |  |  | 127.80µs | 235.12µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 1.963ms |  |  | 1.963ms | 3.693ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 54.86µs |  |  | 54.86µs | 105.52µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 492.25µs |  |  | 492.25µs | 935.82µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 1.947ms |  |  | 1.947ms | 3.807ms | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 5.34µs |  |  | 5.34µs | 9.12µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 44.94µs |  |  | 44.94µs | 74.00µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 176.95µs |  |  | 176.95µs | 292.05µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 57.64µs |  |  | 57.64µs | 135.60µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 32.58µs |  |  | 32.58µs | 75.15µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 34.03µs |  |  | 34.03µs | 71.19µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 195.38µs |  |  | 195.38µs | 343.06µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 47.01µs |  |  | 47.01µs | 72.91µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 518.86µs |  |  | 518.86µs | 791.35µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.55µs |  |  | 6.55µs | 11.37µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 50.83µs |  |  | 50.83µs | 85.24µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 377.79µs |  |  | 377.79µs | 685.02µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.189ms |  |  | 3.189ms | 5.518ms | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 12.488ms |  |  | 12.488ms | 21.557ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 1.788ms |  |  | 1.788ms | 3.257ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 50.879ms |  |  | 50.879ms | 95.555ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 9.421ms |  |  | 9.421ms | 15.961ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 142.49µs |  |  | 142.49µs | 271.66µs | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.315ms |  |  | 1.315ms | 2.641ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 5.158ms |  |  | 5.158ms | 10.516ms | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 202.26µs |  |  | 202.26µs | 323.02µs | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.199ms |  |  | 2.199ms | 3.914ms | 2 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 46.21µs |  |  | 46.21µs | 76.49µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 456.73µs |  |  | 456.73µs | 774.71µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.452ms |  |  | 2.452ms | 4.307ms | 2 |
| external-message-conversion › core: external message tool results › 100 matches | 78.22µs |  |  | 78.22µs | 119.21µs | 2 |
| external-message-conversion › core: external message tool results › 1000 matches | 783.03µs |  |  | 783.03µs | 1.246ms | 2 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.213ms |  |  | 4.213ms | 6.994ms | 2 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 43.33µs |  |  | 43.33µs | 68.86µs | 2 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 418.97µs |  |  | 418.97µs | 698.66µs | 2 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.207ms |  |  | 2.207ms | 3.732ms | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs |  |  | 0.18µs | 0.27µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs |  |  | 0.30µs | 0.48µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs |  |  | 1.58µs | 2.58µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.56µs |  |  | 0.56µs | 1.05µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.97µs |  |  | 3.97µs | 6.51µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 37.82µs |  |  | 37.82µs | 60.22µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 112.53µs |  |  | 112.53µs | 152.09µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 621.25µs |  |  | 621.25µs | 944.47µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 quoted display openers closed after the quote | 438.33µs |  |  | 438.33µs | 714.91µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 unclosed display opener lines | 198.02µs |  |  | 198.02µs | 253.95µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.381ms |  |  | 1.381ms | 1.959ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.23µs |  |  | 118.23µs | 186.44µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 1.834ms |  |  | 1.834ms | 2.589ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 unclosed inline openers on one line | 297.16µs |  |  | 297.16µs | 436.86µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 280.31µs |  |  | 280.31µs | 409.36µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 358.45µs |  |  | 358.45µs | 518.00µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 quoted display openers closed after the quote | 2.719ms |  |  | 2.719ms | 4.438ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 unclosed display opener lines | 1.011ms |  |  | 1.011ms | 1.360ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.066ms |  |  | 5.066ms | 7.392ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 463.69µs |  |  | 463.69µs | 798.11µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.125ms |  |  | 14.125ms | 23.819ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 unclosed inline openers on one line | 853.77µs |  |  | 853.77µs | 1.211ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.301ms |  |  | 2.301ms | 3.997ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.648ms |  |  | 1.648ms | 2.594ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.070ms |  |  | 2.070ms | 3.403ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.244ms |  |  | 2.244ms | 3.598ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.567ms |  |  | 13.567ms | 21.274ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.600ms |  |  | 14.600ms | 22.320ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.230ms |  |  | 1.230ms | 1.773ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.020ms |  |  | 2.020ms | 3.602ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.823ms |  |  | 6.823ms | 11.367ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.570ms |  |  | 1.570ms | 1.985ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.988ms |  |  | 1.988ms | 3.229ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.038ms |  |  | 6.038ms | 9.842ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 175.94µs |  |  | 175.94µs | 348.98µs | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.518ms |  |  | 1.518ms | 2.981ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 189.578ms |  |  | 189.578ms | 344.436ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.434ms |  |  | 7.434ms | 13.336ms | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.20µs |  |  | 1.20µs | 2.47µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.42µs |  |  | 5.42µs | 11.93µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.67µs |  |  | 26.67µs | 53.31µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs |  |  | 4.71µs | 6.01µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.41µs |  |  | 15.41µs | 26.46µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.77µs |  |  | 45.77µs | 58.21µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 186.95µs |  |  | 186.95µs | 347.04µs | 2 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 100 selectors | 51.16µs |  |  | 51.16µs | 132.72µs | 2 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 1000 selectors | 258.70µs |  |  | 258.70µs | 404.90µs | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.081ms |  |  | 4.081ms | 7.170ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 22.986ms |  |  | 22.986ms | 43.750ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 312.426ms |  |  | 312.426ms | 437.986ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 335.09µs |  |  | 335.09µs | 660.69µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 549.61µs |  |  | 549.61µs | 906.95µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 1.852ms |  |  | 1.852ms | 3.554ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 355.08µs |  |  | 355.08µs | 624.44µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.115ms |  |  | 1.115ms | 1.748ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.979ms |  |  | 7.979ms | 16.708ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 310.46µs |  |  | 310.46µs | 636.10µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 753.61µs |  |  | 753.61µs | 1.208ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 4.752ms |  |  | 4.752ms | 12.424ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 133.66µs |  |  | 133.66µs | 325.86µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 258.05µs |  |  | 258.05µs | 484.41µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.393ms |  |  | 1.393ms | 2.915ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 14.74µs |  |  | 14.74µs | 30.56µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 25.45µs |  |  | 25.45µs | 45.99µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 185.99µs |  |  | 185.99µs | 323.32µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 447.87µs |  |  | 447.87µs | 792.62µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 935.15µs |  |  | 935.15µs | 1.273ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.306ms |  |  | 5.306ms | 11.990ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 81.53µs |  |  | 81.53µs | 144.88µs | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 727.45µs |  |  | 727.45µs | 1.283ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 363.27µs |  |  | 363.27µs | 650.72µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 150.08µs |  |  | 150.08µs | 276.41µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.356ms |  |  | 1.356ms | 2.477ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 682.99µs |  |  | 682.99µs | 1.232ms | 2 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 227.07µs |  |  | 227.07µs | 336.18µs | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 13.010ms |  |  | 13.010ms | 21.052ms | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 278.583ms |  |  | 278.583ms | 522.452ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 107.22µs |  |  | 107.22µs | 208.06µs | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 899.11µs |  |  | 899.11µs | 1.719ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 464.69µs |  |  | 464.69µs | 872.55µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 144.46µs |  |  | 144.46µs | 204.82µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 712.72µs |  |  | 712.72µs | 991.12µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 159.33µs |  |  | 159.33µs | 232.82µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 775.76µs |  |  | 775.76µs | 1.072ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.178ms |  |  | 2.178ms | 3.919ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.241ms |  |  | 2.241ms | 3.819ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.184ms |  |  | 2.184ms | 3.762ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.154ms |  |  | 2.154ms | 4.167ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.395ms |  |  | 1.395ms | 2.544ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.122ms |  |  | 2.122ms | 3.575ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.055ms |  |  | 2.055ms | 3.579ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 161.12µs |  |  | 161.12µs | 307.96µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 93.12µs |  |  | 93.12µs | 119.60µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.148ms |  |  | 1.148ms | 1.867ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.674ms |  |  | 1.674ms | 2.716ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.929ms |  |  | 1.929ms | 3.354ms | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 39.29µs |  |  | 39.29µs | 68.00µs | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 41.00µs |  |  | 41.00µs | 67.26µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 96.69µs |  |  | 96.69µs | 164.97µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.020ms |  |  | 1.020ms | 1.713ms | 2 |

informational; points come from different runners of the same class, so read trends, not single deltas.
