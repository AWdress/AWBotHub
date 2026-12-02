# 插件界面工具箱

适用于 v2.0.4.2 及以上版本。Vue 配置组件和插件独立功能页都通过 `props.host` 使用这些能力，不需要导入系统内部文件。页面入口和配置读写见[插件开发指南](PLUGIN_GUIDE.md)。

工具箱沿用当前主题和手机适配。插件仍可自行设计布局与交互，不必把页面做成系统配置表单。

## 1. 可用能力

| 入口 | 用途 |
| --- | --- |
| `host.ui.ConfigForm` | 根据配置 schema 渲染表单，支持 `v-model` 与 `validate()` |
| `host.ui.FieldInput` | 单独渲染一个配置字段 |
| `host.ui.CronInput` | 统一 Cron 编辑器 |
| `host.ui.cron.isValid(value)` / `describe(value)` | 校验 Cron 表达式或生成说明 |
| `host.ui.DataTable` | 分页表格，手机显示为键值列表 |
| `host.ui.EmptyState` / `LoadingState` / `ErrorState` | 空白、加载和可重试错误状态 |
| `host.ui.Dialog` | 由组件状态控制的自定义弹窗 |
| `await host.confirm(options)` | 返回是否确认的 `boolean` |
| `await host.dialog.open(options)` | 打开对话框，返回 `{ accepted, value }` |
| `await host.dialog.alert(options)` | 只有一个确认按钮的提示对话框 |
| `host.dialog.closeAll()` | 关闭当前插件界面创建的服务式对话框 |
| `host.toast.success(message)` / `error(message)` | 显示操作结果提示 |

`host` 属于本次打开的插件界面与登录会话，不要把它存到全局或供另一个插件复用。界面销毁或登录状态改变后，服务式对话框会关闭，旧界面也不能继续弹出通知。插件自己创建的计时器、请求和订阅仍应在组件卸载时取消。

## 2. 配置表单与字段

`ConfigForm` 接收 `schema` 和 `v-model`。通过组件 ref 调用 `validate()`，通过后再用 `host.saveConfig()` 保存；前端校验不替代服务端校验。

```vue
<script setup>
import { onMounted, ref } from 'vue'

const props = defineProps({ host: { type: Object, required: true } })
const ConfigForm = props.host.ui.ConfigForm
const form = ref({ schedule: '0 9 * * *', enabled: false })
const formRef = ref(null)
const busy = ref(false)
const ready = ref(false)
const schema = {
  enabled: { type: 'boolean', label: '启用业务处理' },
  schedule: { type: 'string', format: 'cron', label: '执行时间', required: true },
}

onMounted(async () => {
  try {
    form.value = await props.host.getConfig()
    ready.value = true
  } catch (error) {
    props.host.toast.error(error.message || '读取配置失败')
  }
})

async function save() {
  if (busy.value || !ready.value || !formRef.value?.validate()) return
  busy.value = true
  try {
    await props.host.saveConfig(form.value)
    props.host.toast.success('配置已保存')
  } catch (error) {
    props.host.toast.error(error.message || '保存失败')
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <ConfigForm v-if="ready" ref="formRef" v-model="form" :schema="schema" />
  <button type="button" :disabled="busy || !ready" @click="save">保存</button>
</template>
```

只需要单个字段时使用 `FieldInput`，传入 `spec`、`value`、`name`，监听 `update`。例如：

```vue
<component
  :is="host.ui.FieldInput"
  name="schedule"
  :spec="{ type: 'string', format: 'cron', label: '执行时间' }"
  :value="form.schedule"
  @update="form.schedule = $event"
/>
```

`ConfigForm` 和 `FieldInput` 自动使用当前插件或分身的实例 ID；不要试图改成原插件 ID。敏感值继续按 schema 声明，`getConfig()` 返回的掩码不是明文密钥，不能拿去调用第三方服务；保留未编辑字段时沿用宿主的掩码保留规则，主动查看时按需使用 `host.revealSecret(field)`，不要在初始化时批量读取密钥。

## 3. 分页表格

默认是客户端分页：传入完整 `rows`，用 `v-model:page` 管理当前页。

```vue
<script setup>
import { ref } from 'vue'

const props = defineProps({ host: { type: Object, required: true } })
const DataTable = props.host.ui.DataTable
const page = ref(1)
const columns = [
  { key: 'name', label: '任务' },
  { key: 'count', label: '成功次数', numeric: true },
]
const rows = [
  { id: 'demo-1', name: '示例任务一', count: 3 },
  { id: 'demo-2', name: '示例任务二', count: 5 },
]
</script>

<template>
  <DataTable
    v-model:page="page"
    :columns="columns"
    :rows="rows"
    :page-size="20"
    row-key="id"
    caption="任务记录"
    empty-title="尚无任务记录"
  />
</template>
```

主要参数与扩展：

- `columns`：每列包含 `key`、`label`，可设 `numeric`；`format(value, row)` 返回展示文字。
- `rowKey`：稳定且唯一的行键字段名，也可传入 `(row) => key`。
- `loading`、`error`：展示加载或错误状态；监听 `retry` 自行重新请求。
- `cell-字段名` 插槽：接收 `{ row, value, index }`，用于状态标签或操作按钮。`index` 是当前页内的位置，不是稳定行 ID。
- `empty` 插槽：放置无数据时的操作，例如“新建记录”。
- `page-change`：参数 `{ page, pageSize }`。组件不会自行调用 API。

服务端分页需同时设置 `server-side` 和真实 `total`，`rows` 只传当前页数据；监听 `page-change` 后自行请求该页。不要只传当前页却使用默认客户端分页，否则会错误地只计算这一页。异步请求还应处理取消与新旧响应顺序，避免快速翻页时旧数据覆盖新页。

表格默认转义文字，不把返回值当成 HTML。需要特殊展示时使用 Vue 插槽，不要直接渲染不可信 HTML。

## 4. 空白、加载与错误状态

```vue
<component :is="host.ui.LoadingState" v-if="loading" label="正在读取记录" />
<component
  :is="host.ui.ErrorState"
  v-else-if="error"
  title="暂时无法读取记录"
  :message="error"
  :busy="loading"
  @retry="reload"
/>
<component
  :is="host.ui.EmptyState"
  v-else-if="!rows.length"
  title="尚无记录"
  description="完成第一次操作后，记录会显示在这里。"
>
  <button type="button" @click="createRecord">新建记录</button>
</component>
```

`ErrorState` 可用 `retry-label` 修改按钮文字、`:retryable="false"` 隐藏重试按钮。错误文字应说明下一步，不要包含 Token、Cookie、手机号或原始敏感响应。

## 5. 确认框与服务式对话框

```js
const accepted = await host.confirm({
  title: '清空记录',
  message: '此操作会删除当前插件保存的记录，是否继续？',
  confirmText: '清空',
  cancelText: '取消',
  danger: true,
})
if (!accepted) return
await host.callApi('records/clear', { method: 'POST' })
```

选项包括 `title`、`message`、`confirmText`、`cancelText`、`danger` 和 `width`。只读提示可使用 `await host.dialog.alert({ title, message })`。

自定义内容通过 `component` 与 `props` 传入：

```js
const result = await host.dialog.open({
  title: '选择记录',
  component: RecordPicker,
  props: { initialId: 'demo-1' },
  width: 720,
})
if (result.accepted && result.value !== undefined) {
  selectedId.value = result.value
}
```

`RecordPicker` 接收 `close(value)` 与 `cancel()` props：选择完成后调用 `close(id)`，取消时调用 `cancel()`。底部普通“确定”按钮只表示确认，不会自动提取组件内部数据；需要返回值时必须由自定义组件调用 `close(value)`，并在调用方检查 `value`。

## 6. 由组件控制的弹窗

需要处理状态、复杂页脚或保存中禁止误关时，使用 `host.ui.Dialog`：

```vue
<component
  :is="host.ui.Dialog"
  v-model="open"
  title="编辑记录"
  description="保存前请确认内容。"
  :busy="saving"
  :width="640"
>
  <RecordEditor v-model="draft" />
  <template #footer>
    <button type="button" :disabled="saving" @click="open = false">取消</button>
    <button type="button" :disabled="saving" @click="saveRecord">保存</button>
  </template>
</component>
```

组件统一处理焦点、`Esc`、遮罩与手机适配。`busy` 时不会因 `Esc`、遮罩或关闭按钮而误关，但作者仍可主动修改 `v-model` 关闭；页脚的业务按钮需要自行绑定禁用状态。`:dismissible="false"` 可关闭常规退出入口，此时必须提供可理解的完成或取消路径。

工具箱不会替插件自动保存或判断草稿是否可丢弃；需要时由作者在离开前调用 `host.confirm()`。不要嵌套多层确认，也不要用循环弹窗阻止用户离开。
