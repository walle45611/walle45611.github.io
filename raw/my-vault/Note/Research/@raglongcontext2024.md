---
id: "raglongcontext2024"
type: "paper-conference"
title: "Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach"
issued:
  date-parts:
    - - 2024
      - 11
container-title: "Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: Industry Track"
page: "881-893"
URL: "https://aclanthology.org/2024.emnlp-industry.66/"
DOI: "10.18653/v1/2024.emnlp-industry.66"
language: "en"
author:
  - family: "Li"
    given: "Zhuowan"
  - family: "Li"
    given: "Cheng"
  - family: "Zhang"
    given: "Mingyang"
  - family: "Mei"
    given: "Qiaozhu"
  - family: "Bendersky"
    given: "Michael"
year: "2024"
dateCreated: "2026-12-03"
reading-status: "to-read"
aliases:
  - "Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach"
  - "Self-Route"
tags:
  - "literature_note"
  - "cmu-sage-ai"
attachment:
  - "[[raw/my-vault/Assets/Note/Research/Papers/Retrieval Augmented Generation or Long-Context LLMs - A Comprehensive Study and Hybrid Approach.pdf|PDF]]"
---
# Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach

## 初讀摘要

- 同一份長文件可以用兩種方式回答問題。[[@rag2020|RAG]] 先找出與問題相關的片段，再交給模型回答。Long-Context（LC）則直接讓模型讀整份文件。作者比較了三個模型，發現在這組實驗中，LC 的平均分數都高於 RAG，但需要處理更多 token。
- Self-Route 先讓模型根據檢索片段作答。如果模型判斷片段足以回答，就直接採用答案；如果模型回覆無法回答，才把完整文件和問題交給模型。
- 以 GPT-4o 搭配 Contriever 的結果為例，九項任務的平均分數分別為 RAG 32.60、LC 48.67、Self-Route 48.89。Self-Route 使用的 token 數平均為 LC 的 61.40%。

摘要依據：論文方法與 Table 1。<https://aclanthology.org/2024.emnlp-industry.66/>
