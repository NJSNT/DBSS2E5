# VIA 数据库系统 EER 图可视化

## 完整实体关系图

```mermaid
erDiagram
    Employee {
        string initials PK
        string firstName
        string lastName
        number salary
        string phoneNumber
        string office
    }

    Programme {
        string shortName PK
        string longName
    }

    Course {
        string code PK
        string name
        string curriculum
        string semester
    }

    Campus {
        string name PK
        string address
    }

    Student {
        string studentNumber PK
        string firstName
        string lastName
        number enrollmentYear
    }

    Workshop {
        string name PK
    }

    %% 继承关系
    Employee ||--|| HeadOfProgramme : "is a"
    Employee ||--|| Teacher : "is a"

    %% Head of Programme 管理 Programme
    HeadOfProgramme ||--o{ Programme : "manages"

    %% Programme 拥有 Course（弱实体关系）
    Programme ||--|{ Course : "has"

    %% Teacher 教授 Course
    Teacher ||--o{ Course : "teaches"
    Course }|--|| Teacher : "taught by"

    %% Coordinator 协调 Teacher
    Coordinator ||--o{ Teacher : "coordinates"

    %% Coordinator 汇报给 Head of Programme
    Coordinator }|--o{ HeadOfProgramme : "reports to"

    %% Programme 位于 Campus
    Programme }|--|| Campus : "located at"

    %% Student 注册于 Programme
    Student }|--|| Programme : "enrolled in"

    %% Student 参加 Course
    Student ||--o{ Course : "attends"

    %% Student 参加和教授 Workshop
    Student ||--o{ Workshop : "attends"
    Workshop }|--o| Student : "taught by"

    %% Student 辅导 Student（自关联）
    Student ||--o{ Student : "tutors"
```

## 实体详细信息

### Employee（员工）
- **主键**: initials（姓名首字母）
- **属性**: firstName, lastName, salary, phoneNumber, office
- **子类型**: HeadOfProgramme, Teacher

### Programme（教学项目）
- **主键**: shortName（短名称）
- **属性**: longName（完整描述名称）
- **约束**: 由一个 Head of Programme 管理
- **级联删除**: 删除时自动删除关联的 Course

### Course（课程）
- **主键**: code（课程代码）
- **属性**: name, curriculum, semester
- **弱实体**: 依赖于 Programme
- **关系**: 属于一个 Programme，由多个 Teacher 教授

### Campus（校园）
- **主键**: name（校园名称）
- **属性**: address（地址）

### Student（学生）
- **主键**: studentNumber（学号）
- **属性**: firstName, lastName, enrollmentYear
- **约束**: 必须注册一个 Programme

### Workshop（工作坊）
- **主键**: name（工作坊名称）
- **关系**: 由 Student 讲师教授

## 关系详细说明

### 1. Head of Programme - Programme
- **关系类型**: 1:N（一对多）
- **描述**: 一个 Head of Programme 可以管理多个 Programme
- **约束**: 一个 Programme 只能由一个 Head of Programme 管理

### 2. Programme - Course
- **关系类型**: 1:N（一对多，弱实体）
- **描述**: 一个 Programme 包含多个 Course
- **约束**: Course 是弱实体，删除 Programme 时级联删除 Course

### 3. Teacher - Course
- **关系类型**: M:N（多对多）
- **描述**: 多个 Teacher 可以教授同一个 Course
- **关系属性**: specialization（专业领域）

### 4. Coordinator - Teacher
- **关系类型**: 1:N（一对多）
- **描述**: 一个 Coordinator 可以协调多个 Teacher
- **约束**: Coordinator 必须是 Teacher 的子集

### 5. Coordinator - Head of Programme
- **关系类型**: M:N（多对多）
- **描述**: Coordinator 向 Head of Programme 汇报

### 6. Programme - Campus
- **关系类型**: N:1（多对一）
- **描述**: 多个 Programme 可以位于同一个 Campus
- **约束**: 一个 Programme 必须位于一个 Campus

### 7. Student - Programme
- **关系类型**: N:1（多对一）
- **描述**: 多个 Student 可以注册同一个 Programme
- **约束**: 一个 Student 必须注册一个 Programme

### 8. Student - Course
- **关系类型**: M:N（多对多）
- **描述**: 一个 Student 可以参加多个 Course，一个 Course 有多个 Student 参加

### 9. Student - Workshop
- **关系类型**: M:N（多对多）
- **描述**: 一个 Student 可以参加多个 Workshop
- **讲师关系**: 一个 Workshop 由一个 Student 教授
- **关系属性**: salary（讲师薪资）

### 10. Student - Student (Tutoring)
- **关系类型**: M:N（多对多，自关联）
- **描述**: 一个 Student 可以辅导多个 Student
- **角色**: Tutor（导师）和 Tutee（被辅导学生）

## 在 Astah 中实现的关键点

### 配置显示设置
1. 关闭所有 Methods 的显示
2. 移除所有 Access Modifiers（+, -, #）
3. 不显示数据类型（只显示属性名）
4. 只显示约束标记（{PK}, {PPK}, {CK}）

### 创建实体
1. 使用 Class 工具创建每个实体
2. 在属性后添加约束标记：
   - initials {PK}
   - shortName {PK}
   - code {PK}
   - name {PK}
   - studentNumber {PK}

### 创建关系
1. 使用 Association 工具连接实体
2. 双击关联线设置关系名称和方向
3. 设置两端的 Multiplicity：
   - 1: 必须恰好一个
   - 0..1: 可选
   - 0..*: 零或多个
   - 1..*: 一个或多个

### 创建泛化
1. 使用 Generalization 工具从子类连接到父类
2. HeadOfProgramme 和 Teacher 都继承自 Employee

### 自关联关系
1. 使用 Association 工具从实体连接到自身
2. Coordinator Coordinates Teacher（Employee 自关联）
3. Tutor Tutors Student（Student 自关联）

### 弱实体标记
1. Course 是弱实体，依赖于 Programme
2. 在 Astah 中使用虚线 Association 表示弱实体关系

### 关系属性
1. Teacher-Teaches-Course 关系属性：specialization
2. Student-Teaches-Workshop 关系属性：salary
3. 在 Astah 中使用 Association Class 表示关系属性
