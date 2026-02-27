# Workflow 核心模式详解

## 一、Prompt Chaining（提示链）

### 核心概念
将复杂任务分解为多个子任务，每个子任务由专门的提示驱动，前一个任务的输出作为后一个任务的输入。

### 三种典型模式

#### 1. 线性链（Sequential Chain）
```
输入 → [Prompt A] → 输出A → [Prompt B] → 输出B → [Prompt C] → 最终输出
```

#### 2. 条件链（Conditional Chain / Router）
```
输入 → [决策Prompt] → 判断结果 → 路由到不同的处理分支
         ↓
    [分支A Prompt]    [分支B Prompt]
         ↓                 ↓
     输出A              输出B
```

#### 3. 验证链（Validation Chain）
```
输入 → [生成Prompt] → 初始输出 → [验证Prompt] → 验证结果
                                     ↓
                               [修正Prompt] → 最终输出
```

### 关键区别：Gate vs 验证
- **验证**：只检查输出是否正确（二元判断）
- **Gate**：基于输出结果**决定下一步执行路径**（路由决策）

## 二、Gate（门控/决策点）

### 定义
工作流中的**决策节点**，根据当前状态决定工作流的下一步走向。

### 核心特征
1. **条件判断**：基于输入做出二元或多路决策
2. **流程控制**：决定执行哪个分支或是否继续
3. **质量把关**：确保输出满足特定标准才进入下一阶段

### 三种实现模式

#### 1. 基于规则的Gate（确定性）
```python
def rule_based_gate(model_output):
    if "安全漏洞" in model_output:
        return "紧急处理分支"
    if len(model_output) < 50:
        return "重新生成分支"
    return "继续主流程"
```

#### 2. 基于模型的Gate（智能）
```python
def model_based_gate(model_output):
    gate_prompt = "评估LLM输出质量，返回A/B/C/D..."
    decision = call_fast_llm(gate_prompt)
    return decision_map[decision]  # 映射到具体分支
```

#### 3. 混合Gate（规则+模型+外部API）
```python
def hybrid_gate(code_review_result, git_context):
    decisions = []
    if result["severity"] == "CRITICAL":
        decisions.append("阻断提交")
    if confidence < 0.7:
        decisions.append("低置信度标记")
    # 综合决策逻辑...
```

### 在代码评审中的典型Gate
- **复杂度Gate**：决定深度分析还是快速评审
- **安全Gate**：决定是否阻断提交
- **质量Gate**：决定是否需要人工审核
- **优先级Gate**：决定优化建议的紧急程度

## 三、Routing（路由）模式

### 本质
通过**服务层代码**，根据输入特征（用户角色、问题类型、上下文等）智能选择调用哪个模型、工具或处理流程。

### 实现层次

#### 1. 基于用户角色的路由
```python
if user.role == "JUNIOR_DEV":
    return detailedChain  # 详细指导模式
elif user.role == "SENIOR_DEV":
    return quickChain     # 快速评审模式
```

#### 2. 基于问题类型的路由
```python
problem_type = classifyProblemType(description)
if problem_type == "SECURITY_VULNERABILITY":
    return securityFixChain  # 安全修复链
elif problem_type == "PERFORMANCE_ISSUE":
    return performanceOptimizationChain  # 性能优化链
```

#### 3. 基于模型能力的路由
```python
if features.isComplexReasoning():
    return modelRouter.getModel("CODE_GENERATION")
elif features.isSecurityRelated():
    return modelRouter.getModel("SECURITY_ANALYSIS")
```

### Routing与Gate的关系
- **Routing**：**事前决策**，在开始处理前选择走哪条路
- **Gate**：**事中检查**，在处理过程中检查输出并决定下一步

## 四、Parallelization with Voting（并行与投票）

### Voting的本质
整合多个并行处理结果的智能策略，不仅仅是简单的"少数服从多数"。

### 三种核心策略

#### 1. 多数投票（Majority Voting）
```python
def majority_vote(results):
    from collections import Counter
    return Counter(results).most_common(1)[0][0]
```

#### 2. 加权投票（Weighted Voting）
```python
def weighted_vote(results, weights):
    weighted_scores = {}
    for result, weight in zip(results, weights):
        decision = result["decision"]
        confidence = result.get("confidence", 1.0)
        score = weight * confidence
        weighted_scores[decision] = weighted_scores.get(decision, 0) + score
    return max(weighted_scores.items(), key=lambda x: x[1])[0]
```

#### 3. 共识投票（Consensus Voting）
```python
def consensus_vote(results, threshold=0.7):
    decisions = [r["decision"] for r in results]
    for decision in set(decisions):
        support_rate = decisions.count(decision) / len(results)
        if support_rate >= threshold:
            return decision
    return "NEEDS_HUMAN_REVIEW"  # 未达成共识
```

### 在代码评审中的应用
- **多维度评审**：安全、性能、可维护性等不同角度并行评审
- **多模型评审**：GPT-4、Claude、本地模型同时评审
- **多提示词策略**：同一模型使用不同提示词评审

## 五、Orchestrator-Workers（协调器-工作器）模式

### Orchestrator的核心职责（远不止任务分发）

#### 1. 智能任务调度
```python
def assign_task(self, company_report):
    # 1. 分析任务特征
    task_profile = self.analyze_task(company_report)
    # 2. 选择最优Worker（考虑能力匹配、负载均衡等）
    best_worker = self.select_optimal_worker(task_profile)
    # 3. 分配任务并监控
    return self.dispatch_to_worker(best_worker, company_report)
```

#### 2. 任务分解与流水线处理
```
财报PDF → [OCR Worker] → 文本 → [数据提取Worker] → 结构化数据
    → [财务指标计算Worker] → 指标数据 → [报告生成Worker] → 最终报告
```

#### 3. 容错与恢复机制
```python
def dispatch_with_fault_tolerance(self, task, max_retries=3):
    attempt = 0
    while attempt < max_retries:
        try:
            worker = self.select_worker(task)
            result = worker.process(task)
            if self.validate_result(result):
                return result
        except Exception as e:
            attempt += 1
            self.mark_worker_suspicious(worker)
            time.sleep(2 ** attempt)  # 指数退避重试
```

### Worker的动态能力管理
**Worker能力画像是动态的，不是写死的！**

```python
class DynamicWorker:
    def __init__(self):
        self.base_capabilities = ["通用分析"]  # 基础能力
        self.learned_capabilities = []  # 动态学习的能力
        self.current_role = "通用Worker"
    
    def switch_to_functional_analyst(self, training_package):
        """从行业专家转换为功能专家"""
        # 1. 接收训练包
        # 2. 快速学习核心技能
        # 3. 更新能力画像
        # 4. 开始处理新类型任务
        pass
```

### 调度决策的关键因素
1. **能力匹配**：任务需要的技能 vs Worker具备的技能
2. **行业专长**：公司所属行业 vs Worker的行业专长
3. **负载均衡**：避免某些Worker过载，某些Worker闲置
4. **数据局部性**：如果Worker缓存了相关数据，优先分配
5. **历史表现**：成功率高的Worker获得更多任务

## 六、Evaluator-Optimizer（评估器-优化器）模式

### 如何判断"足够接近最终目标"

#### 1. 多维度评估
```python
class ReportEvaluator:
    def evaluate_report(self, report):
        return {
            "completeness_score": self.check_completeness(report),  # 完整性
            "accuracy_score": self.check_accuracy(report),          # 准确性
            "depth_score": self.check_depth(report),                # 深度
            "coherence_score": self.check_coherence(report),        # 连贯性
            "actionability_score": self.check_actionability(report),# 可操作性
            "overall_score": self.calculate_overall_score()         # 综合分数
        }
```

#### 2. 终止判断策略

##### 阈值判断法
```python
def is_good_enough_threshold(self, evaluation):
    return (evaluation["overall_score"] >= 85 and
            evaluation["accuracy_score"] >= 90)
```

##### 边际收益递减法
```python
def is_good_enough_marginal(self, evaluation_history, current_evaluation):
    # 计算最近改进幅度
    recent_improvements = [...]
    current_improvement = current_score - recent_scores[-1]
    # 如果当前改进小于平均改进的30%，停止
    return current_improvement < avg_improvement * 0.3
```

##### 帕累托最优法
```python
def is_good_enough_pareto(self, evaluation_history, current_evaluation):
    # 检查是否无法在不损害其他指标的情况下改进
    # 如果是帕累托最优，停止
    return is_pareto_optimal
```

#### 3. 综合决策
```python
class TerminationDecider:
    def should_terminate(self, current_evaluation, iteration):
        termination_reasons = []
        
        # 1. 达到最大迭代次数
        if iteration >= max_iterations:
            termination_reasons.append("达到最大迭代次数")
        
        # 2. 达到质量阈值
        if self._threshold_check(current_evaluation):
            termination_reasons.append("达到质量阈值")
        
        # 3. 边际收益递减
        if self._marginal_check(current_evaluation):
            termination_reasons.append("边际收益递减")
        
        # 4. 无显著改进
        if self._no_improvement_check(current_evaluation):
            termination_reasons.append("连续无显著改进")
        
        return bool(termination_reasons), termination_reasons
```

## 七、模式综合应用指南

### 在代码评审Agent中的完整Workflow

```
[用户提交代码]
    ↓
[路由层] → 根据用户角色/问题类型选择主处理链
    ↓
[预处理Gate] → 检查代码复杂度，决定深度分析还是快速评审
    ↓
[并行处理层] → 多维度并行评审（安全、性能、可维护性...）
    ↓
[投票聚合] → 整合各维度结果，生成问题列表
    ↓
[优先级Gate] → 根据问题严重性决定处理优先级
    ↓
[优化循环] → Evaluator评估质量，Optimizer持续改进
    ↓
[最终Gate] → 质量检查，决定是否输出或重新处理
    ↓
[生成报告] → 输出最终评审报告
```

### 设计原则

1. **模块化设计**：每个模式作为独立模块，便于测试和维护
2. **配置驱动**：通过配置文件调整策略参数，无需修改代码
3. **可观测性**：记录每个决策点和处理步骤，便于调试和优化
4. **弹性设计**：系统能够容忍部分组件失败，自动恢复或降级
5. **渐进优化**：先实现核心功能，再逐步添加高级特性

### 实现建议

#### 起步阶段
```python
# 1. 实现简单的线性Prompt链
workflow = SequentialChain([理解Prompt, 分析Prompt, 建议Prompt])

# 2. 添加基本的Gate
workflow = SequentialChain([理解Prompt, 质量Gate, 分析Prompt, 最终Gate])

# 3. 引入并行处理
parallel_results = parallel_execute([安全分析, 性能分析, 代码风格分析])
final_result = majority_vote(parallel_results)
```

#### 进阶阶段
```python
# 1. 实现智能路由
router = SmartRouter()
chain = router.route(user_context, problem_type)

# 2. 添加动态Worker管理
orchestrator = IntelligentOrchestrator()
orchestrator.dynamic_role_management()

# 3. 实现完整的评估优化循环
optimizer = EvaluatorOptimizerLoop(max_iterations=10, quality_threshold=85)
final_result = optimizer.optimize(initial_report)
```

#### 生产阶段
```python
# 1. 完整的微服务架构
# 2. 监控和告警系统
# 3. 自动扩缩容
# 4. A/B测试和渐进式发布
# 5. 基于反馈的持续学习
```

### 关键指标监控

1. **处理时间**：每个阶段的耗时，识别瓶颈
2. **成功率**：各处理链的成功率，优化薄弱环节
3. **资源利用率**：Worker负载均衡情况
4. **质量指标**：评估分数的分布和趋势
5. **用户满意度**：最终用户的反馈评分

## 八、常见问题与解决方案

### Q1: Gate和验证有什么区别？
- **验证**：检查输出是否正确（对/错）
- **Gate**：基于输出决定下一步行动（路由决策）

### Q2: 如何避免无限循环？
- 设置最大迭代次数
- 监控边际收益递减
- 实现超时机制
- 添加人工审核点

### Q3: Worker分工应该按什么标准？
- 初期：按功能分工（提取、分析、报告）
- 中期：混合分工（行业专家 + 功能专家）
- 成熟期：动态分工（根据负载自动调整）

### Q4: 如何确定优化何时停止？
- 绝对标准：达到预设质量阈值
- 相对标准：改进幅度小于成本
- 统计标准：分数已收敛到稳定区间
- 实用标准：达到时间或预算限制

### Q5: 如何保证系统的可扩展性？
- 无状态设计：Worker不保存会话状态
- 消息队列：解耦任务分发和处理
- 容器化部署：便于快速扩缩容
- 服务发现：动态管理Worker集群

## 九、总结

Workflow模式是大模型应用系统设计的核心框架，通过合理组合Prompt Chaining、Gate、Routing、Parallelization、Orchestrator-Workers、Evaluator-Optimizer等模式，可以构建出：

1. **智能的**：能够根据上下文做出合理决策
2. **健壮的**：能够容忍错误和异常
3. **高效的**：合理利用资源，快速完成任务
4. **可扩展的**：能够应对规模增长
5. **可维护的**：便于调试、优化和扩展

在实际项目中，建议从简单模式开始，逐步增加复杂度，始终以实际业务需求为导向，避免过度设计。同时，重视监控和反馈，持续优化系统表现。