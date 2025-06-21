## el-form中的ref处理

- 对于形如：  
    ```html
    <el-form :model="form" :ref="formRef" label-width="80px">
        ....
    </el-form>
    ```
    来说，经常出现对`:ref`值的处理。在*Element-Plus*中，添加了名为 **`InstanceType<typeof ElForm>`** 的种类。其可用于标注`ref`的参数对象是`ElForm`类型的实例。  
- 使用了 **`InstanceType<typeof ElForm>`** 后，便可以使用`ElForm`的方法对实例进行操作： 
    ```javascript
    import {ElForm} from 'element-plus' // 引入Element-Plus的ElForm类型
    ```
    1. 调用`resetFields()`方法重置表单:  
        ```javascript
        const retForm = () => {
            if (queryFormRef.value) {
                queryFormRef.value.resetFields();
            }
        }
        ``` 
    2. 调用`validate()`方法对整个表单进行校验：  
        ```javascript
        const validateForm = () => {
            if (queryFormRef.value) {
                queryFormRef.value.validate((valid) => {
                    if (valid) {
                        console.log('表单校验通过');
                    } else {
                        console.log('表单校验不通过');
                    }
                })
            }
        }
        ``` 
    3. 调用`validateField()`方法对单个表单项/单个字段进行校验：  
        ```javascript
        const validateField = () => {
            if (queryFormRef.value) {
                queryFormRef.value.validateField('xxx', (valid) => {
                    if (valid) {
                        console.log('xxx 校验通过');
                    } else {
                        console.log('xxx 校验不通过',valid);
                    }
                })
            }
        }
        ``` 
    4. 调用`clearValidate()`方法清除校验：  
        ```javascript
        const clearValidate = () => {
            if (queryFormRef.value) {
                queryFormRef.value.clearValidate();
            }
        }
        ```   
    5. 调用`scrollToField()`方法滚动到指定表单项:  
        ```javascript
        const scrollToRegisteredAgentShipNum = () => {
            if (queryFormRef.value) {
                queryFormRef.value.scrollToField('xxx'); // 设置滚动函数
            }
        }
        ``` 
        ```html
        <!-- 设置滚动按钮，点击可以跳转到表单对应的字段填写处 -->
        <el-button @click="scrollToRegisteredAgentShipNum">滚动到xxx</el-button>
        ```

 
 
