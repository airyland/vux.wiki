

### 按钮

按钮常见的操作场景：确定(primary)、取消(default)、警示(warn).

### 属性

属性名称  | 类型 | 默认值 | 可选值
------------- | ------------- | --------| -------------
type  | string | primary | primary, default, warn
disabled | bool | false | false, true | 是否为禁用状态
text | string |  | 动态按钮文字绑定

### 示例

```
<btn type="primary">submit</btn>
```
> 当希望动态改变按钮文字时，请使用`text`属性

```
<btn :text.sync="sometext" @click="this.sometext='processing'"></btn>
```
