# VIA 数据库系统需求文档

## 引言

本文档定义了 VIA 机构管理系统的数据库需求，用于跟踪员工、教学项目、课程、学生以及相关活动和关系。

## 词汇表

- **员工 (Employee)**: VIA 的所有工作人员，包括 Head of Programme、Teacher 和其他职位
- **教学项目 (Programme)**: 学习项目，具有短名称和长描述名称
- **课程 (Course)**: 教学项目下的具体课程，具有代码、名称、课程大纲和学期信息
- **校园 (Campus)**: 教学地点，具有名称和地址
- **学生 (Student)**: 注册参加教学项目的人员
- **工作坊 (Workshop)**: 由学生讲师教授的额外活动
- **导师 (Tutor)**: 协助其他学生的学生

## 需求

### 需求 1: 员工信息管理

**用户故事:** 作为管理员，我想要存储和管理员工信息，以便跟踪 VIA 的所有工作人员

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 存储员工的姓名首字母作为唯一标识符
2. WHILE 系统运行，系统 SHALL 存储员工的名字
3. WHILE 系统运行，系统 SHALL 存储员工的姓氏
4. WHILE 系统运行，系统 SHALL 存储员工的薪资
5. WHILE 系统运行，系统 SHALL 存储员工的电话号码
6. WHILE 系统运行，系统 SHALL 存储员工的办公室信息

### 需求 2: 教学项目管理

**用户故事:** 作为 Head of Programme，我想要管理教学项目，以便组织课程和学生

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 存储教学项目的短名称作为唯一标识符
2. WHILE 系统运行，系统 SHALL 存储教学项目的完整描述名称
3. WHEN 一个 Head of Programme 创建教学项目，系统 SHALL 关联该教学项目到创建者
4. WHILE 系统运行，系统 SHALL 确保 Head of Programme 可以管理多个教学项目
5. WHILE 系统运行，系统 SHALL 确保一个教学项目只能由一个 Head of Programme 管理
6. WHEN 删除教学项目，系统 SHALL 级联删除关联的课程
7. WHILE 系统运行，系统 SHALL 记录教学项目所在的校园

### 需求 3: 课程管理

**用户故事:** 作为教学项目管理者，我想要管理教学项目下的课程，以便安排教学内容

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 存储课程的唯一代码作为标识符
2. WHILE 系统运行，系统 SHALL 存储课程的名称
3. WHILE 系统运行，系统 SHALL 存储课程的大纲
4. WHILE 系统运行，系统 SHALL 存储课程所属的学期
5. WHILE 系统运行，系统 SHALL 关联课程到所属的教学项目
6. WHEN 多名教师教授同一课程，系统 SHALL 支持多个教师与课程的关联
7. WHILE 系统运行，系统 SHALL 记录教授课程的教师及其专业领域

### 需求 4: 教师管理

**用户故事:** 作为教学项目管理者，我想要管理教师信息，以便安排教学任务

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 存储教师的专业领域
2. WHILE 系统运行，系统 SHALL 标识具有协调员角色的教师
3. WHILE 系统运行，系统 SHALL 记录协调员负责的教师团队
4. WHILE 系统运行，系统 SHALL 记录协调员所属的 Head of Programme
5. WHILE 系统运行，系统 SHALL 记录教师教授的课程

### 需求 5: 校园管理

**用户故事:** 作为管理员，我想要管理校园信息，以便记录教学地点

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 存储校园的名称
2. WHILE 系统运行，系统 SHALL 存储校园的地址
3. WHILE 系统运行，系统 SHALL 记录教学项目所在的校园

### 需求 6: 学生管理

**用户故事:** 作为管理员，我想要管理学生信息，以便跟踪学生的注册和学习情况

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 存储学生的学号作为唯一标识符
2. WHILE 系统运行，系统 SHALL 存储学生的名字
3. WHILE 系统运行，系统 SHALL 存储学生的姓氏
4. WHILE 系统运行，系统 SHALL 存储学生的入学年份
5. WHILE 系统运行，系统 SHALL 记录学生注册的教学项目
6. WHILE 系统运行，系统 SHALL 记录学生参加的课程
7. WHILE 系统运行，系统 SHALL 支持学生参加工作坊

### 需求 7: 工作坊管理

**用户故事:** 作为学生，我想要参加工作坊，以便从同学那里学习额外技能

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 存储工作坊的名称
2. WHILE 系统运行，系统 SHALL 记录工作坊的讲师（学生）
3. WHILE 系统运行，系统 SHALL 存储学生讲师的薪资信息
4. WHILE 系统运行，系统 SHALL 记录参加工作坊的学生

### 需求 8: 导师管理

**用户故事:** 作为学生，我想要成为其他学生的导师，以便帮助同学学习

#### Acceptance Criteria

1. WHILE 系统运行，系统 SHALL 标识具有导师角色的学生
2. WHILE 系统运行，系统 SHALL 记录导师指导的学生
3. WHILE 系统运行，系统 SHALL 支持一个导师指导多个学生
4. WHILE 系统运行，系统 SHALL 支持一个学生有多个导师

### 需求 9: 数据完整性约束

**用户故事:** 作为系统，我想要维护数据完整性，以便确保数据的一致性

#### Acceptance Criteria

1. WHEN 删除教学项目，系统 SHALL 级联删除该教学项目的所有课程
2. WHEN 删除课程，系统 SHALL 删除该课程与教师的所有关联
3. WHILE 系统运行，系统 SHALL 确保外键引用的实体存在
4. WHILE 系统运行，系统 SHALL 确保主键的唯一性
