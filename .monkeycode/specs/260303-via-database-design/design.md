# VIA 数据库系统设计文档

Feature Name: 260303-via-database-design
Updated: 2026-03-03

## 描述

本文档为 VIA 机构管理系统提供增强实体关系（EER）图设计，用于管理员工、教学项目、课程、学生及相关活动。设计使用类图（Class Diagram）格式表示 ER 图，隐藏面向对象编程相关的信息。

## 实体关系图设计

### 实体（Entities）

使用 Astah 类图中的类（Class）表示以下实体：

#### 1. Employee（员工）
- **属性**:
  - initials {PK} - 姓名（首字母，主键）
  - firstName - 名字
  - lastName - 姓氏
  - salary - 薪资
  - phoneNumber - 电话号码
  - office - 办公室

#### 2. Programme（教学项目）
- **属性**:
  - shortName {PK} - 短名称（主键）
  - longName - 完整描述名称

#### 3. Course（课程）
- **属性**:
  - code {PK} - 课程代码（主键）
  - name - 课程名称
  - curriculum - 课程大纲
  - semester - 学期

#### 4. Campus（校园）
- **属性**:
  - name {PK} - 校园名称（主键）
  - address - 地址

#### 5. Student（学生）
- **属性**:
  - studentNumber {PK} - 学号（主键）
  - firstName - 名字
  - lastName - 姓氏
  - enrollmentYear - 入学年份

#### 6. Workshop（工作坊）
- **属性**:
  - name {PK} - 工作坊名称（主键）

### 关系（Relationships）

使用 Astah 类图中的关联线（Association）连接实体，包含以下信息：
- 关系名称（动词）
- 阅读方向（箭头）
- 多重性（Multiplicity）

#### 1. Head of Programme 管理 Programme
- **关系**: Head of Programme Manages Programme
- **方向**: 从 Employee 到 Programme
- **多重性**: 0..* (一个 Head of Programme 可以管理多个教学项目)
- **多重性**: 0..1 (一个教学项目由一个 Head of Programme 管理)

#### 2. Programme 拥有 Course
- **关系**: Programme Has Course
- **方向**: 从 Programme 到 Course
- **多重性**: 1..* (一个教学项目有多个课程)
- **多重性**: 1 (一个课程属于一个教学项目)
- **约束**: 弱实体关系（Course 是弱实体，依赖于 Programme）

#### 3. Teacher 教授 Course
- **关系**: Teacher Teaches Course
- **方向**: 从 Employee 到 Course
- **多重性**: 0..* (一个教师可以教授多个课程)
- **多重性**: 0..* (一个课程可以由多个教师教授)
- **属性**: specialization - 专业领域

#### 4. Coordinator 协调 Teacher
- **关系**: Coordinator Coordinates Teacher
- **方向**: 从 Employee 到 Employee（自关联）
- **多重性**: 0..* (一个协调员可以协调多个教师)
- **多重性**: 0..1 (一个教师由一个协调员协调)
- **约束**: Coordinator 角色必须是 Teacher

#### 5. Coordinator 汇报给 Head of Programme
- **关系**: Coordinator Reports To Head of Programme
- **方向**: 从 Employee（Coordinator）到 Employee（Head of Programme）
- **多重性**: 0..* (一个 Coordinator 汇报给多个 Head of Programme)
- **多重性**: 0..* (一个 Head of Programme 接收多个 Coordinator 的汇报)

#### 6. Programme 位于 Campus
- **关系**: Programme Located At Campus
- **方向**: 从 Programme 到 Campus
- **多重性**: 0..* (一个校园有多个教学项目)
- **多重性**: 1 (一个教学项目位于一个校园)

#### 7. Student 注册于 Programme
- **关系**: Student Enrolled In Programme
- **方向**: 从 Student 到 Programme
- **多重性**: 1 (一个学生必须注册一个教学项目)
- **多重性**: 0..* (一个教学项目有多个学生)

#### 8. Student 参加 Course
- **关系**: Student Attends Course
- **方向**: 从 Student 到 Course
- **多重性**: 0..* (一个学生可以参加多个课程)
- **多重性**: 0..* (一个课程有多个学生参加)

#### 9. Student 参加 Workshop
- **关系**: Student Attends Workshop
- **方向**: 从 Student 到 Workshop
- **多重性**: 0..* (一个学生可以参加多个工作坊)
- **多重性**: 0..* (一个工作坊有多个学生参加)

#### 10. Student 讲授 Workshop
- **关系**: Student Teaches Workshop
- **方向**: 从 Student 到 Workshop
- **多重性**: 0..* (一个学生可以教授多个工作坊)
- **多重性**: 0..1 (一个工作坊由一个学生教授)
- **属性**: salary - 讲师薪资

#### 11. Student 辅导 Student
- **关系**: Tutor Tutors Student
- **方向**: 从 Student 到 Student（自关联）
- **多重性**: 0..* (一个导师可以辅导多个学生)
- **多重性**: 0..* (一个学生可以有多个导师)

### 泛化/特化关系（Generalization/Specialization）

#### Employee 的子类型
Employee 是一个泛化实体，具有以下特化：

1. **Head of Programme**:
   - 继承 Employee 的所有属性
   - 拥有"管理教学项目"的关系

2. **Teacher**:
   - 继承 Employee 的所有属性
   - 拥有"教授课程"和"专业领域"属性
   - 可以具有 Coordinator 角色

3. **其他员工**:
   - 继承 Employee 的所有属性
   - 不具有特殊角色

### 数据完整性约束

#### 主键（Primary Keys）
- Employee.initials {PK}
- Programme.shortName {PK}
- Course.code {PK}
- Campus.name {PK}
- Student.studentNumber {PK}
- Workshop.name {PK}

#### 级联删除（Cascade Delete）
- WHEN 删除 Programme，系统 SHALL 级联删除关联的所有 Course
- WHEN 删除 Course，系统 SHALL 删除该课程与 Teacher 的所有关联
- WHEN 删除 Workshop，系统 SHALL 删除与 Student 的所有关联

#### 约束
- 一个 Programme 必须位于至少一个 Campus
- 一个 Student 必须注册在一个 Programme
- 一个 Workshop 必须有一个 Student 作为讲师

## 在 Astah 中创建 EER 图的步骤

### 1. 配置 Astah 显示设置
- 隐藏所有 Methods（方法）
- 移除 Access Modifiers（访问修饰符 +, -, #）
- 不显示具体的数据类型（int, String 等）
- 只显示属性名称和约束（{PK}）

### 2. 创建实体（使用 Class）
- 为每个实体创建 Class
- 在 Class 中添加属性
- 在主键属性后添加 {PK}
- 在复合主键部分添加 {PPK}
- 在候选键属性后添加 {CK}

### 3. 创建关系（使用 Association）
- 使用 Association 工具连接实体
- 双击关联线设置名称
- 设置方向箭头
- 在两端设置多重性（Multiplicity）
  - 1: 必须恰好一个
  - 0..1: 零个或一个
  - 0..*: 零个或多个
  - 1..*: 一个或多个

### 4. 创建泛化关系（使用 Generalization）
- 从子类型（Head of Programme, Teacher）绘制 Generalization 到父类型（Employee）
- 确保 Employee 包含所有共享属性

### 5. 添加关系属性
- Teacher Teaches Course 关系添加属性：specialization
- Student Teaches Workshop 关系添加属性：salary

### 6. 标记弱实体
- Course 是弱实体，依赖于 Programme
- 在 Astah 中，可以使用虚线或注释标记这种依赖关系

### 7. 标记自关联关系
- Coordinator Coordinates Teacher（Employee 自关联）
- Tutor Tutors Student（Student 自关联）
- 使用关联线从实体连接到自身

## 参考链接

- Astah 三元关系教程: https://astahblog.com/2019/02/18/ternary-association/
- Astah ER 图配置指南: https://troelsmortensen.github.io/CodeLabs/Tutorials/EERDiagramInAstah/Page.html
- ER 建模视频教程: https://www.youtube.com/playlist?list=PL5I0mJDB37i-ZCdNLYcxDpDjg1RR3cJ7T
