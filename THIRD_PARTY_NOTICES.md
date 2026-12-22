# Third-party notices

This repository is mixed-license. Original code and documentation are licensed under [MITNC-1.0](LICENSE), except for the portions listed below. Those portions remain under the upstream MIT License and are not covered by MITNC-1.0.

## DeepSeek Harness

Parts of `src/client.ts` are adapted from [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (reviewed at commit `9e7a0955611d0ce6ad198b8b750cbb90ee1d120b`):

- Token formatting and cache-hit percentage helpers are adapted from `packages/client/ui-chat/src/client/chat/token-format.ts`.
- The usage-dialog styling and presentation follow the shipped `stat-dialog` UI in `packages/client/ui-chat/src/client/chat/`.

Copyright (c) 2026 DeepSeek

The original code is subject to the following license:

```text
MIT License

Copyright (c) 2026 DeepSeek

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
