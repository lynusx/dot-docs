## 任务目标

将指定 API 列表按**功能语义**进行分组，输出为结构化的 YAML 文件。输入输出文件名保持同名，仅扩展名由 `.txt` 改为 `.yaml`。

---

## 输入格式

- 文件：`.txt`，UTF-8 编码
- 内容：从 Flutter/Dart 包源码中提取的公开 API 名称列表
- 分隔符：`,`（逗号），无空格
- API 类型涵盖：class、enum、mixin、typedef、top-level function、常量/属性（`k`前缀）、exception、extension type、extension 等

### 示例输入（`animation_api_list.txt`）

```
AlwaysStoppedAnimation,Animatable,AnimatableCallback,Animation,AnimationBehavior,AnimationController,AnimationEagerListenerMixin,AnimationLazyListenerMixin,AnimationLocalListenersMixin,AnimationLocalStatusListenersMixin,AnimationMax,AnimationMean,AnimationMin,AnimationStatus,AnimationStatusListener,AnimationStyle,AnimationWithParentMixin,CatmullRomCurve,CatmullRomSpline,ColorTween,CompoundAnimation,ConstantTween,Cubic,Curve,Curve2D,Curve2DSample,CurveTween,CurvedAnimation,Curves,ElasticInCurve,ElasticInOutCurve,ElasticOutCurve,FlippedCurve,FlippedTweenSequence,IntTween,Interval,ParametricCurve,ProxyAnimation,RectTween,ReverseAnimation,ReverseTween,SawTooth,SizeTween,Split,StepTween,ThreePointCubic,Threshold,TrainHoppingAnimation,Tween,TweenSequence,TweenSequenceItem,ValueListenableTransformer,kAlwaysCompleteAnimation,kAlwaysDismissedAnimation
```

---

## 输出格式

- 文件：与输入同名的 `.yaml`
- 结构：嵌套字典，层级为 `一级分类 > 二级分类 > [三级分类] > API列表`
- 叶子节点为有序列表，按重要程度降序排列

### 示例输出（`animation_api_list.yaml`）

```yaml
动画与过渡:
  动画控制器与状态:
    - AnimationController
    - Animation
    - AnimationStatus
    - AnimationStatusListener
    - AnimationBehavior
    - AnimationStyle
    - ProxyAnimation
    - ReverseAnimation
    - TrainHoppingAnimation
    - CompoundAnimation
    - AnimationMax
    - AnimationMean
    - AnimationMin
    - ValueListenableTransformer
    - kAlwaysCompleteAnimation
    - kAlwaysDismissedAnimation
    - AlwaysStoppedAnimation
  插值与补间动画:
    - Tween
    - CurveTween
    - ColorTween
    - RectTween
    - SizeTween
    - IntTween
    - StepTween
    - ConstantTween
    - TweenSequence
    - TweenSequenceItem
    - FlippedTweenSequence
    - ReverseTween
    - Animatable
    - AnimatableCallback
  曲线体系:
    - Curves
    - Curve
    - Cubic
    - Interval
    - Threshold
    - SawTooth
    - ElasticInCurve
    - ElasticInOutCurve
    - ElasticOutCurve
    - FlippedCurve
    - CatmullRomCurve
    - CatmullRomSpline
    - ThreePointCubic
    - ParametricCurve
    - Curve2D
    - Curve2DSample
  动画混入与监听:
    - AnimationWithParentMixin
    - AnimationEagerListenerMixin
    - AnimationLazyListenerMixin
    - AnimationLocalListenersMixin
    - AnimationLocalStatusListenersMixin
  曲线动画包装:
    - CurvedAnimation
    - Split
```

---

## 执行流程（四步）

### Step1: 解析与清洗

- 按 `,` 分割输入字符串，去除首尾空格
- 过滤空字符串
- 保留所有 API 原名，不做大小写转换

### Step2: 功能分组

按以下原则将每个 API 归入唯一分类：

| 原则               | 说明                                                                                                             |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **功能优先于类型** | 不按 class/enum/mixin 等声明类型分桶。例如 `AnimatedContainer`（class）与其相关的 `AnimationStyle`（enum）应同组 |
| **一 API 一归属**  | 每个 API 在整棵树中只出现一次                                                                                    |
| **基类随子类**     | 抽象基类（如 `Curve`、`Tween`）应放在其具体实现类（如 `Cubic`、`ColorTween`）所在的同一组，不单独拆分到无关类别  |
| **兜底桶**         | 创建"其他"模糊分类。若某 API 确实无法归入现有任何组，记录到“其它”。                                              |

### Step3: 层级展开

- **默认二级**：`一级分类 > 二级分类 > API列表`
- **触发三级拆分**：当某个二级分类下 API 数量 **≥ 8 个** 时，必须进一步拆分为三级分类；数量 **< 8 个** 时保持二级，不强制拆分
- **允许跨分支深度不一致**：不同一级分类下的层级深度可以不同
- **一级分类数量**：以"一眼能定位大致方向"为准，通常 4～10 个为宜

### Step4: 排序与校验

1. 按"重要程度排序规则"对每个叶子列表排序
2. 执行**去重校验**：将所有叶子节点展平为一维列表，检查：
   - 总条目数是否等于输入条目数
   - 是否有重复项（Counter 计数 > 1）
   - 是否有遗漏项（集合差集）
3. 若发现重复，保留语义最贴切分类中的项，删除其余；若发现遗漏，补充到合理位置

---

## 层级与命名规则

### 命名约束

- 使用**简洁中文短语**，体现功能而非实现类型
- **禁止字符**：`/` `\` `:` `*` `?` `"` `<` `>` `|`（文件系统非法字符）以及 YAML 特殊歧义符号
- 风格统一：使用名词短语，避免动词开头；不加标点符号结尾

### 命名示例

| 层级 | 好示例         | 差示例                                    |
| ---- | -------------- | ----------------------------------------- |
| 一级 | 动画与过渡     | animation（英文）/ 动画相关的东西（口语） |
| 二级 | 插值与补间动画 | Tween 类（按类型）/ 补间（过于简略）      |
| 三级 | 弹性曲线族     | 各种 Curve（模糊）/ Elastic 相关（英文）  |

### 三级命名分类要求

必须体现组内条目的**共同功能特征**，使人不看具体条目也能推测内容：

- ✅ "边框装饰体系" → 预期含 `Border`、`BorderSide`、`BorderRadius` 等
- ✅ "表格列宽策略" → 预期含 `FlexColumnWidth`、`FixedColumnWidth` 等
- ❌ "一些类" / "工具方法" / "辅助项"

---

## 重要程度排序规则（组内降序）

对每个叶子列表中的 API 按以下优先级排序（权重从高到低）：

1. **高频入口**：官方文档、教程、样板代码中反复出现的"门面 API"（如 `AnimationController`、`Tween`、`Curves`）
2. **基础依赖**：同组内其他成员的抽象基类或被广泛依赖的基础类型（如 `Animation`、`Curve`），即使开发者不直接实例化
3. **标准设施**：某功能的"标准入口"或 Builder 类（如 `TweenAnimationBuilder` 之于隐式动画）
4. **具体实现**：常用的具体实现类（如 `Cubic`、`ColorTween`）
5. **边缘/内部实现**：极少被应用层直接引用的内部类或工具类
6. **枚举与类型定义**：enum、typedef 统一排在组内**最后**（但在其内部可按字母序或逻辑序排列）

**同权重时**：按字母升序排列，保证确定性。

---

## 边界情况处理

| 场景                           | 处理策略                                                                                             |
| ------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Extension**                  | 按 `on Xxx` 的目标类型功能归类，而非按扩展名本身。如 `on Animation` 的 extension 归入动画组          |
| **Extension Type**             | 按其所封装/替代的核心功能归类                                                                        |
| **Mixin**                      | 按其所提供能力的**使用场景**归类。如 `AnimationEagerListenerMixin` 归入"动画监听"而非单独建 mixin 组 |
| **Top-level 常量**（`k` 前缀） | 按语义功能归类。如 `kAlwaysCompleteAnimation` 归入动画控制器组                                       |
| **Private API**（`_` 前缀）    | 若输入中包含，同样按功能归类，不剔除                                                                 |
| **typedef / enum**             | 始终跟随其最相关的主要 class 功能组，不单独按类型分桶                                                |
| **Exception / Error**          | 按其所服务的功能领域归类。如 `AnimationError` 归入动画组                                             |
| **无法确定语义**               | 列入`其它`，最终输出时将该列表作为 YAML 末尾的独立节点 `其它分类`:                                   |

---

## 执行后自检清单

输出 YAML 前，必须确认以下检查项全部通过：

- [ ] **数量守恒**：YAML 中所有叶子节点 API 总数 = 输入 `.txt` 中 API 总数
- [ ] **无重复**：展平后的 API 列表无重复项
- [ ] **无兜底桶**：不存在名为"其他""杂项""未分类""misc""other"的分类（除非用户明确要求保留）
- [ ] **层级合理**：不存在只有 1 个 API 的三级分类（若拆分后某三级分类仅 1 项，应上提合并）
- [ ] **命名合法**：所有分类名不含文件系统非法字符
- [ ] **排序完成**：每个叶子列表已按重要程度降序排列，enum/typedef 位于组内末尾
- [ ] **格式正确**：YAML 缩进统一为 2 个空格，无语法错误

---
