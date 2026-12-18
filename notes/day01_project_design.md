# MiniMind-Intent: Project Design

## 1. Research Motivation
本项目研究：当用户用带否定、指代、省略、自我修正的自然中文下指令时，轻量语言模型能否正确选择工具并填对参数。我们结合语言学知识设计最小对立训练数据，并探索后训练方法，提升模型在真实对话中工具调用的可靠性。
## 2. Research Question
### RQ1: Model Evaluation

MiniMind 在处理不同语言学现象时，是否存在明显的
性能差异？

### RQ2: Data Augmentation

在相同训练数据量下，加入语言学最小对立样本能否
提高模型的工具调用准确率？

### RQ3: Post-training

On-Policy Distillation 能否进一步降低模型的错误工具调用率？

### RQ4: Model Architecture

不同模型架构对多轮指令理解能力和推理效率有什么影响？
## 3. Base Model
- Model: MiniMind-3
- Repository: https://github.com/jingyaogong/minimind
- Fork Repository: https://github.com/emmachen05/minimind
- Base Commit: `6c774d8`
- Framework: PyTorch

## 4. Linguistic Phenomena

本项目选取否定、指代消解和自我修正三种语言现象， 通过构造最小对立样本（Minimal Pairs及对照样本，考察模型对用户意图的理解能力。

实验场景为日历助手，假设明天和后天各有一场会议， 分别对应 M1 和 M2，且均已开启提醒。

### 4.1 Negation

| Input | Label |
|-------|-------|
| 明天的会议需要取消。 | CANCEL_EVENT(M1) |
| 明天的会议不需要取消。 | KEEP |

两句仅相差一个否定成分“不”，但预期动作完全不同。
考察模型能否识别否定语义，避免仅凭“取消”这一关键词触发工具调用。

### 4.2 Coreference Resolution

| Input | Label |
|-------|-------|
| 后天的会议和明天的会议，取消前者。 | CANCEL_EVENT(M2) |
| 后天的会议和明天的会议，取消后者。 | CANCEL_EVENT(M1) |

仅改变指代词，保持动作类型不变。
特意将实体的出现顺序与时间顺序反置， 以考察模型能否正确解析指代关系并选择对应参数。

### 4.3 Self-repair

| Input | Label |
|-------|-------|
| 明天的会议提醒关掉就行。 | DISABLE_REMINDER(M1) |
| 明天的会议提醒关掉就行……等等，不对，直接取消这个会议吧。 | CANCEL_EVENT(M1) |
| 明天的会议提醒关掉就行……等等，不对。 | ASK |

分别对应无修正、完整自我修正和不完整自我修正。 考察模型能否更新已失效的意图，保留仍然有效的指代信息， 并在新意图不明确时主动请求澄清。
## 5. Evaluation Metrics
### Primary Metrics

- **Execution Accuracy**：模型执行后的环境状态及交互行为
  符合用户预期的样本比例。

- **Minimal Pair Accuracy**：一组最小对立样本中，
  两条指令均被正确处理的样本组比例。

### Diagnostic Metrics

- **Action Accuracy**：模型正确预测动作类型的样本比例。

- **Argument Accuracy**：在正确选择工具的样本中，
  模型正确预测全部工具参数的比例。

## 6. Hypothesis
- **H1:** 相比单轮指令，模型在涉及跨轮次指代和意图修正的对话中更容易出现参数预测错误，导致Execution Accuracy下降。

- **H2:** 在训练数据量相同的条件下，引入语言学最小对立样本能够提高模型在未见表达上的 Minimal Pair Accuracy，并改善Action Accuracy和Argument Accuracy。

- **H3:** 相比仅使用 SFT，进一步引入 OPD 能够提高模型在多轮交互中的 Execution Accuracy。

- **H4:** 相比原始 Transformer，采用KDA混合注意力架构能够在较长上下文下降低推理开销，同时维持相近的任务执行准确率。