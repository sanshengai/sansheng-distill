# 书籍派发入口：范围检查与实际提示一起执行

## 生产与审阅范围

**蒸馏不是替原书做学术审计。原书的事实、案例与作者判断默认接受为来源，不逐条外查真假；检查的是“有没有忠实、完整地讲清原书”。** 不因育儿、心理学、年代久远或模型声称“可能误读”自动扩成事实审判。原文没给研究设计、页码或提名机构，不构成蒸馏缺陷；不为每句作者主张追加免责声明。

只开放两类书外补查：①已有具体变化线索的过时内容，附原书位置、变化理由及当前资料，保留作者原意，另作简短更新；②用户明确授权的具体外查对象。书龄10年/20年本身不证明过时。不把普通书升级为研究项目。独立新写的学科总览/站故事、明确承诺科学支持的证据卡和当前医疗等操作指导，按各自契约核自己新增的主张，不能反向要求全书事实重证；已有消费者需证据卡时明确适配，不能伪签科学通过。

**实际派发入口**：普通书不自动派内容审核。批量模型任务使用 本页的单一清单及 `scripts/run_book_wave.py`；范围检查在实际请求之前执行，并向最终提示注入禁区，保存清单和实际任务哈希。已有项目驱动须接入同一编译检查，不直接派未检查任务。操作类型须如实申报；结构门不能识破所有自然语言越界，也不证明内容正确。

用户另要求内容审阅时，用 `requested_review` 记录授权，限一次有效审阅及变化处修复。审阅范围与采用意见仍运行 `scripts/verify_book_review_scope.py`，协议由读者版§5维护；不为写作任务伪造一份审阅范围。

**用户明确取消内容审核时**：停止全部书本内容审阅任务，包括名为来源忠实度的整轮复审；并行仅做生产。只修明确的缺章、坏文件、图片错位和页面功能问题。书页采用 `reader-production-v1` 制作记录，填写用户指令、来源/正文哈希与实际装配检查，`content_review_performed:false`，不得伪填 `fidelity:reviewed` 或语义覆盖签收。该记录表示生产交付，不表示内容或科学审核通过。已有审阅不重跑。本规则优先于路线参考里的默认审核步骤。

新书审阅收据用 `reader-review-v2`，内嵌通过校验的 `review_scope`，由实际书页验收调用同一范围门；`reader-review-v1` 仅兼容已存在旧收据，新任务不得生成v1逃过范围门。仅获授权的内容审阅默认一次有效审阅、一次定点修正；误报、次要措辞与忠实原书但未经外查的记载，不能作为新一轮审核触发条件。

## 批量派发

当项目用外部模型批量生产普通书时，先读本页。单一任务清单同时保存操作类型与执行契约；不另维护一份会漂移的“审核计划”。书籍任务用 `scripts/run_book_wave.py` 包装项目既有执行器，不直接把未经范围检查的任务交给模型。项目已有驱动时将同一 `compile_manifest` 接在请求前，不再串联一个重复模型车道。

这层检查发生在凭证读取和请求之前；默认 production_only。它拒绝空清单、遗漏契约、重复ID、无授权内容审阅、无具体例外的外查和没有明确缺陷的修复，并把实际禁区加入每个最终模型提示。它不理解所有自然语言，不能识破把审稿伪装成写作的所有语义越界；主控须如实标操作，不把结构PASS说成无误审阅或原书真实。

## 单一清单

```json
{
  "run_id": "book-batch-01",
  "book_contract": {
    "schema": "book-wave-contract-v1",
    "book_facts": "accept_as_source",
    "review_mode": "production_only",
    "exceptions": []
  },
  "jobs": [{
    "job_id": "book-a-ch01",
    "book_id": "book-a",
    "operation": "write",
    "task": "本章来源与完整写作任务；使用当前消费者字段。"
  }]
}
```

普通生产操作为 source_prepare/write/derive/render/functional_check；targeted_repair 必须给 `issue`（已经发现的具体制作问题）。content_review 仅在 review_mode=requested_review 且 `review_authorization` 记录用户明确要求和范围时允许，学科标签与旧模板不构成授权。

external_check 必须引用 `exception_id`：例外有 id/kind/claim/source_location；kind=dated_update 另有 change_reason/current_source，kind=authorized_external_check 另有 user_authorization。书龄不能替代具体变化线索。必要更新可在 production_only 中定项执行，不反向授权全书审核。

## 先本地校验，再一次实际派发

```sh
python3 scripts/run_book_wave.py --manifest /absolute/path/jobs.json --dry-run
python3 scripts/run_book_wave.py --manifest /absolute/path/jobs.json \
  --project-runner /absolute/path/project/run_coding_plan_wave.py \
  --output-dir /absolute/path/new-results --gateway coding \
  --model <用户或项目指定模型> --max-workers <实际可用并发>
```

输出、推理与超时参数按既有项目执行器传递；套餐、模型和并发必须显式指定。项目执行器仍负责真实全球槽位、认证、响应终态和模型漂移，包装层不复制这些能力。它目前适配 run_coding_plan_wave.py 的参数/输出格式；别的驱动先做真实最小适配，不声称通用支持。

实际调用保存 `book-wave-execution.json`，含清单哈希、执行契约、每个实际提示哈希及执行器退出码。用模型回执 task_sha256 对照这份记录；不能只写“已运行范围门”。结构通过不证明内容质量，执行器成功也不等于页面或官网完成。

失败只重试对应 job：`--job-ids book-a-ch01`，使用新输出目录；成功组和来源未变的已有成果复用。清单不得静默截断长来源。无新输入或新失败不再跑同一波来“更放心”。
