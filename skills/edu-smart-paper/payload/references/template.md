# 智能组卷 — 输出模板（references/template.md）

## 一、标准输出结构 `QuizSet`（扩展字段）

```
QuizSet:
  title: <试卷名>
  subject: <学科>
  grade: <年级>
  total: <总分>
  duration: <分钟>
  difficulty_dist: {2: <题数>, 3: <题数>, 4: <题数>}
  items:
    - type: 选择/填空/解答/实验/开放
      stem: <题干>
      options: ["A...","B...","C...","D..."]   # 仅选择题
      answer: <答案>
      analysis: <解析，讲清思路与典型错因>
      kp: {subject, grade, name, difficulty, prerequisites:[]}
      difficulty: <1-5>
      score: <分值>
    - ...
  layout_tips: <排版建议>
```

规则：
- 每题必带 `difficulty` 与 `kp`，难度曲线由易到难。
- `analysis` 须讲清"为什么对、典型错在哪"。
- Σ`score` = `total`；时长 ≈ Σ(题量×单题均时)。

## 二、完整真实示例（九年级物理·欧姆定律，单元测 60min/100分）

```
QuizSet:
  title: 欧姆定律单元测验
  subject: 物理
  grade: 九年级
  total: 100
  duration: 60
  difficulty_dist: {2: 4, 3: 3, 4: 2}
  items:
    - type: 选择
      stem: "一段导体两端电压为 6V 时电流为 2A，其电阻为？"
      options: ["A.3Ω","B.12Ω","C.0.33Ω","D.8Ω"]
      answer: "A"
      analysis: "由 R=U/I=6/2=3Ω。错选B者误用 U×I，需强调电阻定义式。"
      kp: {subject:物理, grade:九年级, name:欧姆定律, difficulty:2, prerequisites:["电流电压概念"]}
      difficulty: 2
      score: 5
    - type: 选择
      stem: "保持电压不变，导体电阻增大，电流将？"
      options: ["A.增大","B.减小","C.不变","D.先增后减"]
      answer: "B"
      analysis: "I=U/R，U 不变 R 增大则 I 减小，考查对公式的定性理解。"
      kp: {subject:物理, grade:九年级, name:欧姆定律, difficulty:2, prerequisites:["欧姆定律"]}
      difficulty: 2
      score: 5
    - type: 填空
      stem: "两电阻串联，R1=10Ω、R2=20Ω，总电阻为 __ Ω。"
      answer: "30"
      analysis: "串联 R总=R1+R2=30Ω；易错点：误把串联当并联算成 1/(1/10+1/20)。"
      kp: {subject:物理, grade:九年级, name:电阻的串并联, difficulty:3, prerequisites:["欧姆定律"]}
      difficulty: 3
      score: 6
    - type: 填空
      stem: "某用电器标有'6V 3W'，其正常工作电流为 __ A。"
      answer: "0.5"
      analysis: "由 P=UI 得 I=P/U=3/6=0.5A。"
      kp: {subject:物理, grade:九年级, name:电功率, difficulty:3, prerequisites:["欧姆定律","电功率公式"]}
      difficulty: 3
      score: 6
    - type: 解答
      stem: "如图，R=12Ω 接在 24V 电源上。(1)求电流；(2)若再串联一个 12Ω 电阻，求新电流。"
      answer: "(1)2A (2)1A"
      analysis: "铺垫：I=U/R=24/12=2A；核心：串联后 R总=24Ω，I=24/24=1A。评分点：公式2分+代入1分+结果1分。"
      kp: {subject:物理, grade:九年级, name:欧姆定律应用, difficulty:4, prerequisites:["电阻的串并联"]}
      difficulty: 4
      score: 16
    - type: 解答
      stem: "探究电流与电压关系实验：应控制 __ 不变，改变 __ 并读取 __。"
      answer: "电阻；电压；电流"
      analysis: "控制变量法：研究 I-U 关系须保持电阻不变。考查实验设计思想。"
      kp: {subject:物理, grade:九年级, name:探究电流与电压关系, difficulty:4, prerequisites:["控制变量法","欧姆定律"]}
      difficulty: 4
      score: 12
    - type: 选择
      stem: "伏安法测电阻，若电压表并联在滑动变阻器两端，会导致？"
      options: ["A.测出总电阻","B.测出待测电阻","C.无法读数","D.电源短路"]
      answer: "A"
      analysis: "电压表测的是变阻器分压，结合电流表算得的是总电阻，属典型接错线情形。"
      kp: {subject:物理, grade:九年级, name:伏安法测电阻, difficulty:3, prerequisites:["欧姆定律"]}
      difficulty: 3
      score: 5
    - type: 填空
      stem: "电流表必须 __ 联在电路中，电压表必须 __ 联。"
      answer: "串；并"
      analysis: "基础仪器使用规范，须熟记。"
      kp: {subject:物理, grade:九年级, name:电表使用, difficulty:2, prerequisites:["电流电压概念"]}
      difficulty: 2
      score: 5
    - type: 选择
      stem: "下列做法符合安全用电的是？"
      options: ["A.用湿手拔插头","B.保险丝用铜丝代替","C.金属外壳接地","D.高压线下放风筝"]
      answer: "C"
      analysis: "金属外壳接地防漏电触电；其余均危险。"
      kp: {subject:物理, grade:九年级, name:安全用电, difficulty:2, prerequisites:[]}
      difficulty: 2
      score: 5
  layout_tips: "客观题1-7占正面（留答题区）；解答题8-9另起一页，预留作图与计算过程区；末页附参考答案与评分标准。"
```
