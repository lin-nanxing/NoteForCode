## MySQL中的函数定义及应用  
--- 

- 在SQL的服务器中可以定义函数来简化计算，优化代码结构，提高效率；  
- 对于MySQL来说，函数格式为：   
  ```sql
  DELIMITER  
  //
  -- 定义函数头 
  CREATE FUNCTION function_name(parameter1 type1,parameter2 type2,...) 
  -- 设置返回值类型 
    RETURNS type  
    -- 前者表示函数对于相同输入始终返回相同输出，后者则返回随机或者动态结果
    [DETERMINISTIC|NOT DETERMINISTIC]  
    -- 定义程序执行时的权限上下文
    [SQL SECURITY {DEFINER | INVOKER}]
    -- 定义函数体
    BEGIN
        -- 函数逻辑
        ....
    END
  ```  

- 对于权限上下文来说：  
    1. 默认情况下是`DEFINER`;  
    2. `DEFINER` 表示 **以函数/过程创建者的权限执行**，适合需要提升权限的场景，如令普通用户访问受限表；  
    3. `INVOKER` 表示 **以调用者权限执行**，适合确保调用者有足够的权限的场景；  

- 对于函数体来说，有许多种书写方式：
    1. 函数体中可以包含`DECLARE`声明，声明变量，通过变量来接受数据或执行计算：  
        ```sql
        begin
            declare var1 type1; -- 声明变量
            set var1 = value; -- 给变量赋值
            return var1; -- 将变量作为返回值返回
        end
        ```   
    2. 使用select语句来返回结果：    
        ```sql
        begin 
            declare var1 type1; -- 声明变量
            select 
                ... into var1 -- 通过select对变量赋值
            from table1
            where ...
            return var1; -- 返回变量
        end
        ```   
    3. 通过选择语句来返回结果： 
        ```sql
        begin 
            declare var1 type1;
            if condition1 then -- if语句开头
                sentence1 
            else 
                sentence2  
            end if -- 结束if语句  
            return var1; -- 返回变量
        end  

        或者

        begin 
            declare var1 type1;
            case 
                when xxx then yyy
                ....
                else zzz 
            end as var1;
            return var1; -- 返回变量
        end  
        ```  
    4. 通过循环语句来返回结果：  
        ```sql
        begin 
            declare var1 type1;
            declare var2 type2;
            while condition1 do -- while...do标准格式
                set var1 = var1*var2;
                set var2 = var2+1; 
            end while -- 结束循环体
            return var1; 
        end
        ```  
- 对于定义的函数，我们可以直接调用，无论select、where、insert，可以结合表数据，也可以单独列出（`看数据依赖性`）  

- 对于函数的信息，我们可以：  
    1. 查看函数信息：  
        ```sql
        SHOW FUNCTION status [like 'function_name']; 
        ```  
    2. 显示函数定义：  
        ```sql
        SHOW CREATE FUNCTION function_name; 
        ```  
    3. 删除函数：  
        ```sql
        DROP FUNCTION function_name;
        ``` 
 
