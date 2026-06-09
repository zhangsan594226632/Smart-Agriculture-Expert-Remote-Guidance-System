
# 资料获取  点击  [**《基于springboot+vue智慧农业专家远程指导系统》资料**](https://nwqbsc0rm1n.feishu.cn/docx/QnFZdiPRloKSzwxY7hdc6MLUnlb)
---

## 一、项目概述
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c3c7b727b1d342c58f9c14de7864acff.png#pic_center)
### 1\.1 项目背景

传统农业生产模式下，农户在种植过程中面临**技术指导滞后、病虫害诊断不及时、信息获取渠道有限**等痛点，导致生产效率低下、农产品质量不稳定。随着数字乡村战略推进与智慧农业发展，亟需搭建一套高效、便捷的线上服务平台，打通农户与农业专家之间的沟通壁垒，实现农业技术的远程指导与精准服务。

### 1\.2 项目目标

- 构建一个集**农户服务、专家指导、后台管理**于一体的智慧农业服务平台；

- 实现农业知识共享、专家在线咨询、论坛交流互动、农业信息推送等核心功能；

- 提升农户种植技术水平，降低生产风险，助力农业数字化转型；

- 为农业管理部门提供数据支撑，实现农业生产过程的信息化管理。

### 1\.3 系统角色与权限

|角色|核心权限|
|---|---|
|农户|浏览农业知识、查看天气预报、发布论坛帖子、咨询专家、收藏专家 / 知识、查看农业新闻|
|专家|回复农户咨询、发布农业知识、参与论坛交流、管理个人中心、查看聊天记录|
|管理员|系统管理、农户 / 专家信息管理、知识库 / 知识分类管理、农作物管理、论坛管理、天气预报管理|

---


## 二、技术栈说明

### 2\.1 后端技术

- **核心框架**：SpringBoot 2\.7\.x，简化开发流程，实现快速部署；

- **ORM 框架**：MyBatis\-Plus，简化数据库 CRUD 操作，支持条件查询、分页；

- **数据库**：MySQL 8\.0，关系型数据库，存储用户信息、知识数据、业务日志；

- **工具依赖**：Lombok（简化实体类）、Swagger（接口文档生成）、Redis（可选，缓存热点数据）；

- **安全框架**：Spring Security \+ JWT，实现用户认证与权限控制。

### 2\.2 前端技术

- **核心框架**：Vue 3（Composition API），构建响应式前端页面；

- **UI 组件库**：Element Plus，提供表单、表格、弹窗等基础组件；

- **路由管理**：Vue Router，实现页面路由跳转与权限控制；

- **状态管理**：Pinia，管理用户登录状态、全局数据；

- **数据可视化**：ECharts，实现种植统计、天气统计图表展示；

- **HTTP 请求**：Axios，与后端进行接口交互。

### 2\.3 开发与部署

- **开发工具**：IDEA / VS Code、Navicat、Postman；

- **项目构建**：Maven（后端）、npm/yarn（前端）；

- **部署方式**：前后端分离部署，后端部署在 Tomcat，前端打包后部署在 Nginx；

- **版本控制**：Git，实现代码版本管理与团队协作。

---

## 三、系统功能设计

### 3\.1 系统整体架构



### 3\.2 前台系统功能模块

#### 3\.2\.1 农户模块

- **网站首页**：展示系统公告、专家推荐、农业新闻、天气预报信息；

- **专家模块**：查看专家列表、专家详情、收藏专家、发起咨询；

- **知识库**：按知识分类浏览农业知识，支持按知识名称、适用对象、地区、专家姓名查询；

- **天气预报**：查看地区实时天气、未来天气预测信息；

- **论坛交流**：发布帖子、回复评论、浏览他人帖子、互动交流；

- **农业新闻**：查看农业相关政策、技术资讯、行业动态；

- **个人中心**：修改个人信息、查看收藏的专家 / 知识、查看咨询记录。

#### 3\.2\.2 专家模块

- **网站首页**：查看系统公告、平台数据统计；

- **个人中心**：完善个人信息、修改密码、管理咨询回复记录；

- **论坛交流**：参与论坛讨论、回复农户问题、发布技术帖子；

- **聊天记录**：查看与农户的咨询对话历史；

- **回复咨询**：接收农户咨询请求，提供文字 / 图片形式的指导建议。

### 3\.3 后台管理系统功能模块

- **系统管理**：系统公告管理、用户角色管理、菜单管理、日志管理；

- **农户管理**：农户信息的增删改查、状态审核、信息导出；

- **专家管理**：专家信息审核、资质管理、账号状态维护；

- **知识分类管理**：农业知识分类的创建、编辑、删除，支持多级分类；

- **知识库管理**：农业知识的发布、编辑、删除、审核，支持图文内容；

- **农作物管理**：农作物品种信息管理、种植统计数据维护；

- **天气预报管理**：地区天气信息的录入、更新、维护；

- **论坛交流管理**：帖子审核、置顶 / 取消置顶、删除违规帖子、评论管理；

- **数据统计**：农作物种植数据可视化、天气数据统计、用户活跃度分析。

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/67ce2479adf545fe978131fe03b7ba89.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4f5dc977d63f42f4811a9cfcfad3f570.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/257eda22c794439c9b1f3da56d9df58b.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7fb1da536c1040d3a6585198a4662d8b.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/25d5f4900e8f4098b4d0996de84acf2f.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ffc59bb01dd54ff1b777d142adc6abfb.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b893d329c00147fba6426138552b003c.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4c798ad5390344bab9733db69e7b2499.png#pic_center)

## 四、数据库设计

### 4\.1 核心数据表结构

#### 4\.1\.1 用户表（user）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键 ID|
|username|varchar\(50\)|账号|
|password|varchar\(100\)|密码（加密存储）|
|real\_name|varchar\(50\)|真实姓名|
|phone|varchar\(20\)|手机号|
|role|tinyint|角色：1 \- 农户 2 \- 专家 3 \- 管理员|
|status|tinyint|状态：0 \- 禁用 1 \- 启用|
|create\_time|datetime|创建时间|
|update\_time|datetime|更新时间|

#### 4\.1\.2 专家信息表（expert）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键 ID|
|user\_id|bigint|关联用户 ID|
|specialty|varchar\(100\)|专业领域|
|title|varchar\(50\)|职称|
|intro|text|专家简介|
|avatar|varchar\(255\)|头像路径|
|audit\_status|tinyint|审核状态：0 \- 待审核 1 \- 通过 2 \- 驳回|

#### 4\.1\.3 知识分类表（knowledge\_category）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键 ID|
|name|varchar\(50\)|分类名称|
|parent\_id|bigint|父分类 ID（0 为一级分类）|
|sort|int|排序|
|status|tinyint|状态：0 \- 禁用 1 \- 启用|

#### 4\.1\.4 农业知识表（knowledge）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键 ID|
|category\_id|bigint|关联分类 ID|
|expert\_id|bigint|关联专家 ID|
|name|varchar\(100\)|知识名称|
|content|text|知识内容|
|applicable\_object|varchar\(100\)|适用对象|
|region|varchar\(100\)|适用地区|
|cover|varchar\(255\)|封面图片|
|view\_count|int|浏览量|
|like\_count|int|点赞数|
|create\_time|datetime|创建时间|

#### 4\.1\.5 论坛帖子表（forum\_post）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键 ID|
|user\_id|bigint|发布用户 ID|
|title|varchar\(100\)|帖子标题|
|content|text|帖子内容|
|status|tinyint|状态：0 \- 关闭 1 \- 开放|
|is\_top|tinyint|是否置顶：0 \- 否 1 \- 是|
|top\_time|datetime|置顶时间|
|create\_time|datetime|创建时间|

#### 4\.1\.6 天气预报表（weather）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键 ID|
|region|varchar\(50\)|地区|
|date|date|日期|
|weather|varchar\(20\)|天气状况|
|temperature|varchar\(20\)|温度|
|wind|varchar\(50\)|风向风力|
|humidity|varchar\(20\)|湿度|

#### 4\.1\.7 咨询记录表（consultation）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键 ID|
|farmer\_id|bigint|农户 ID|
|expert\_id|bigint|专家 ID|
|question|text|咨询问题|
|answer|text|专家回复|
|status|tinyint|状态：0 \- 待回复 1 \- 已回复|
|create\_time|datetime|创建时间|
|reply\_time|datetime|回复时间|

---

## 五、核心功能实现

### 5\.1 用户认证与权限控制

- 实现基于 JWT 的用户登录认证，生成 Token 并存储在前端；

- 前端通过路由守卫控制页面访问权限，后端通过拦截器验证 Token；

- 基于角色的权限控制（RBAC），不同角色访问不同的接口与页面。

### 5\.2 知识库管理与检索

- 后端实现农业知识的 CRUD 接口，支持按分类、关键词、地区等条件查询；

- 前端实现分页加载、搜索筛选、知识详情展示功能；

- 支持知识点赞、收藏、浏览量统计功能。

### 5\.3 专家咨询与聊天功能

- 农户发起咨询请求，系统将请求推送给对应专家；

- 专家在个人中心查看咨询列表，回复农户问题；

- 实现聊天记录的存储与查询，支持文字、图片消息交互。

### 5\.4 论坛交流功能

- 农户与专家均可发布帖子、评论、回复；

- 管理员后台可审核帖子、置顶 / 删除违规内容；

- 前端实现帖子列表、详情、评论互动、分页加载。

### 5\.5 数据可视化统计

- 管理员后台展示农作物种植统计图表（折线图）；

- 天气数据统计（饼图），直观展示地区天气分布；

- 系统用户活跃度、知识浏览量等数据的可视化展示。

---

## 六、系统测试

### 6\.1 功能测试

- 对各模块核心功能进行单元测试与集成测试，验证功能是否符合需求；

- 测试用例覆盖正常场景、异常场景（如重复提交、权限越界）；

- 验证不同角色的权限控制是否有效。

### 6\.2 性能测试

- 测试系统并发访问能力，确保多用户同时访问时系统响应正常；

- 测试数据库查询性能，优化慢查询语句，确保数据加载效率；

- 前端页面加载速度测试，优化静态资源加载，提升用户体验。

### 6\.3 兼容性测试

- 测试系统在主流浏览器（Chrome、Edge、Firefox）中的兼容性；

- 测试不同屏幕尺寸下的响应式布局，确保页面显示正常。

---

## 七、部署与运行

### 7\.1 环境准备

- 安装 JDK 1\.8\+、Maven 3\.6\+、Node\.js 16\+、MySQL 8\.0；

- 创建 MySQL 数据库，导入项目 SQL 脚本；

- 配置后端 application\.yml 文件中的数据库连接信息。

### 7\.2 后端部署

1. 进入后端项目目录，执行`mvn clean package`打包项目；

2. 将生成的 jar 包上传至服务器，执行`java -jar xxx.jar`启动项目；

3. 验证后端接口是否正常访问（如 Swagger 文档地址）。

### 7\.3 前端部署

1. 进入前端项目目录，执行`npm install`安装依赖；

2. 执行`npm run build`打包前端项目；

3. 将 dist 目录下的文件部署至 Nginx 服务器，配置反向代理指向后端接口地址；

4. 启动 Nginx，访问前端页面验证系统是否正常运行。

---

## 八、项目总结与展望

### 8\.1 项目总结

本项目基于 SpringBoot\+Vue\+MySQL 技术栈，实现了智慧农业专家远程指导系统的核心功能，搭建了农户与专家之间的沟通桥梁，为农户提供了便捷的农业技术服务。系统采用前后端分离架构，界面友好、操作简便，具有良好的扩展性与可维护性。

### 8\.2 未来展望

- 引入物联网设备数据对接，实现农业生产环境的实时监测与智能预警；

- 增加视频咨询功能，支持农户与专家的实时视频连线；

- 接入 AI 智能问答系统，为农户提供 7×24 小时的自动化咨询服务；

- 优化移动端适配，开发微信小程序版本，提升农户使用便捷性。

---

## 附录：核心代码示例

### 后端用户登录接口（SpringBoot）

​```java
@RestController
@RequestMapping("/api/user")
public class UserController {

    @Autowired
    private UserService userService;

    @PostMapping("/login")
    public Result login(@RequestBody LoginDTO loginDTO) {
        User user = userService.login(loginDTO);
        if (user == null) {
            return Result.error("账号或密码错误");
        }
        // 生成JWT Token
        String token = JwtUtil.generateToken(user.getId(), user.getRole());
        Map<String, Object> data = new HashMap<>();
        data.put("token", token);
        data.put("userInfo", user);
        return Result.success(data);
    }
}
```

### 前端知识库查询页面（Vue3 \+ Element Plus）

```vue
<template>
  <div class="knowledge-container">
    <el-tabs v-model="activeCategory" @tab-change="handleCategoryChange">
      <el-tab-pane label="全部" name="0" />
      <el-tab-pane 
        v-for="item in categoryList" 
        :key="item.id" 
        :label="item.name" 
        :name="String(item.id)" 
      />
    </el-tabs>

    <el-form :model="queryForm" inline class="query-form">
      <el-form-item label="知识名称">
        <el-input v-model="queryForm.name" placeholder="请输入知识名称" />
      </el-form-item>
      <el-form-item label="适用对象">
        <el-input v-model="queryForm.applicableObject" placeholder="请输入适用对象" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
      </el-form-item>
    </el-form>

    <div class="knowledge-list">
      <div v-for="item in knowledgeList" :key="item.id" class="knowledge-item">
        <el-image :src="item.cover" class="cover" />
        <div class="info">
          <h3>{{ item.name }}</h3>
          <p>{{ item.content.substring(0, 50) }}...</p>
          <div class="meta">
            <span>浏览量：{{ item.viewCount }}</span>
            <span>点赞数：{{ item.likeCount }}</span>
          </div>
        </div>
      </div>
    </div>

    <el-pagination 
      v-model:current-page="pageNum" 
      v-model:page-size="pageSize" 
      :total="total" 
      @current-change="handlePageChange" 
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { ElMessage } from 'element-plus'
import { getKnowledgeList, getCategoryList } from '@/api/knowledge'

const activeCategory = ref('0')
const categoryList = ref([])
const queryForm = ref({ name: '', applicableObject: '' })
const knowledgeList = ref([])
const pageNum = ref(1)
const pageSize = ref(10)
const total = ref(0)

const fetchCategoryList = async () => {
  const res = await getCategoryList()
  categoryList.value = res.data
}

const fetchKnowledgeList = async () => {
  const params = {
    categoryId: activeCategory.value === '0' ? null : activeCategory.value,
    ...queryForm.value,
    pageNum: pageNum.value,
    pageSize: pageSize.value
  }
  const res = await getKnowledgeList(params)
  knowledgeList.value = res.data.list
  total.value = res.data.total
}

const handleCategoryChange = () => {
  pageNum.value = 1
  fetchKnowledgeList()
}

const handleQuery = () => {
  pageNum.value = 1
  fetchKnowledgeList()
}

const handlePageChange = () => {
  fetchKnowledgeList()
}

onMounted(() => {
  fetchCategoryList()
  fetchKnowledgeList()
})
</script>
```

