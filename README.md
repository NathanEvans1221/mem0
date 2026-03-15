# mem0

> **Universal memory layer for AI Agents** | [mem0.ai](https://mem0.ai) | [GitHub](https://github.com/mem0ai/mem0) | [Discord](https://mem0.dev/DiG) | [Demo](https://mem0.dev/demo)

[![Stars](https://img.shields.io/github/stars/mem0ai/mem0)](https://github.com/mem0ai/mem0/stargazers)
[![PyPI](https://img.shields.io/pypi/v/mem0ai)](https://pypi.org/project/mem0ai/)
[![NPM](https://img.shields.io/npm/v/mem0ai)](https://www.npmjs.com/package/mem0ai)
[![License](https://img.shields.io/github/license/mem0ai/mem0)](https://github.com/mem0ai/mem0/blob/main/LICENSE)
[![Python](https://img.shields.io/github/languages/top/mem0ai/mem0?color=python)]()
[![Y Combinator S24](https://img.shields.io/badge/Y%20Combinator-S24-orange)](https://www.ycombinator.com/companies/mem0)

---

## 簡介

[Mem0](https://mem0.ai) ("mem-zero") 為 AI 助理和代理程式提供智慧記憶層，實現個人化 AI 互動。它能記住使用者偏好、適應個人需求，並隨時間持續學習，是客服聊天機器人、AI 助理和自主系統的理想選擇。

---

## 🔥 研究亮點

- **+26% 準確率** - 超越 OpenAI Memory (LOCOMO 基準測試)
- **91% 更快回應** - 比全上下文方式更高效，確保大規模低延遲
- **90% 更少 Token 消耗** - 降低成本同時保持品質
- [閱讀完整論文](https://mem0.ai/research)

---

## 主要功能

### 核心能力

- **多層級記憶** - 無縫保留使用者、會話和代理狀態，實現自適應個人化
- **開發者友好** - 直觀 API、跨平台 SDK，以及完全托管服務選項

### 應用場景

- **AI 助理** - 一致且富含上下文的對話
- **客服支援** - 記住過往工單和使用者歷史，提供客製化幫助
- **醫療健康** - 追蹤病患偏好和歷史，提供個人化照護
- **生產力與遊戲** - 根據使用者行為自適應工作流程和環境

---

## 🚀 快速開始

### 安裝

```bash
# pip
pip install mem0ai

# npm
npm install mem0ai
```

### 基本使用

Mem0 需要 LLM 來運作，預設使用 `gpt-4.1-nano-2025-04-14` (OpenAI)，同時支援多種 LLM。

```python
from openai import OpenAI
from mem0 import Memory

openai_client = OpenAI()
memory = Memory()

def chat_with_memories(message: str, user_id: str = "default_user") -> str:
    # 檢索相關記憶
    relevant_memories = memory.search(query=message, user_id=user_id, limit=3)
    memories_str = "\n".join(f"- {entry['memory']}" for entry in relevant_memories["results"])

    # 生成回應
    system_prompt = f"You are a helpful AI. Answer the question based on query and memories.\nUser Memories:\n{memories_str}"
    messages = [{"role": "system", "content": system_prompt}, {"role": "user", "content": message}]
    response = openai_client.chat.completions.create(model="gpt-4.1-nano-2025-04-14", messages=messages)
    assistant_response = response.choices[0].message.content

    # 從對話中建立新記憶
    messages.append({"role": "assistant", "content": assistant_response})
    memory.add(messages, user_id=user_id)

    return assistant_response

def main():
    print("Chat with AI (type 'exit' to quit)")
    while True:
        user_input = input("You: ").strip()
        if user_input.lower() == 'exit':
            print("Goodbye!")
            break
        print(f"AI: {chat_with_memories(user_input)}")

if __name__ == "__main__":
    main()
```

更多詳細整合步驟請參考 [Quickstart](https://docs.mem0.ai/quickstart) 和 [API Reference](https://docs.mem0.ai/api-reference)。

---

## 🔗 整合與範例

- **ChatGPT with Memory** - Mem0 驅動的個人化聊天 ([Live Demo](https://mem0.dev/demo))
- **Browser Extension** - 跨 ChatGPT、Perplexity 和 Claude 儲存記憶 ([Chrome Extension](https://chromewebstore.google.com/detail/onihkkbipkfeijkadecaafbgagkhglop))
- **Langgraph Support** - 使用 Langgraph + Mem0 建構客服機器人 ([Guide](https://docs.mem0.ai/integrations/langgraph))
- **CrewAI Integration** - 使用 Mem0 客製化 CrewAI 輸出 ([Example](https://docs.mem0.ai/integrations/crewai))

---

## 📚 文件與支援

- 完整文件：[https://docs.mem0.ai](https://docs.mem0.ai)
- 社群：[Discord](https://mem0.dev/DiG) · [Twitter](https://x.com/mem0ai)
- 聯絡：[founders@mem0.ai](mailto:founders@mem0.ai)

---

## 引用

如果在你的研究中使用 mem0，請引用：

```bibtex
@article{mem0,
  title={Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory},
  author={Chhikara, Prateek and Khant, Dev and Aryan, Saket and Singh, Taranjeet and Yadav, Deshraj},
  journal={arXiv preprint arXiv:2504.19413},
  year={2025}
}
```

---

## ⚖️ 授權

Apache 2.0 - 詳見 [LICENSE](https://github.com/mem0ai/mem0/blob/main/LICENSE) 檔案。

---

## 相關連結

- [mem0 官方網站](https://mem0.ai)
- [mem0 論文 (arXiv)](https://mem0.ai/research)
- [OpenMemory](https://mem0.dev/openmemory)
- [Discord 社群](https://mem0.dev/DiG)
