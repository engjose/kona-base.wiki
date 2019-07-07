### 主要功能
kona-base-model 主要封装了一系列pojo的基础模型,具体划分如下:
* po-对接持久层对象; 
* vo-与视图层交互的基类; 
* dto-rpc通信数据传输对象; 
* 基本的anno && enums基础枚举的包;

### 基础模型介绍

* BaseReq 统一请求基类
BaseReq其实是一个空类, 具体可以根据自己业务统一实现, 这里主要为了请求参数统一设计, 我们的业务系统请求参数基础其即可

##### BaseResp 统一响应基类
BaseResp 主要定义了统一响应的基类, code-响应码; msg-响应消息; data-不同的响应body; errorLevel: 当异常时具体的错误级别(客户端, 服务端异常等...),具体见代码汇总的枚举
```java
/**
 * @author : Yuan.Pan 2019/6/29 1:33 PM
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
@SuppressWarnings("unchecked")
public class BaseResp<T> {

    /** 返回码 */
    private String code = "0000";

    /** 返回消息 */
    private String msg = "操作成功";

    /** 返回数据 */
    private T data;

    /** 错误级别 */
    private String errorLevel;

    public static BaseResp SUCCESS = new BaseResp("0000", "操作成功", null, null);
    public static BaseResp SERVER_SYS_ERROR = new BaseResp("5000", "系统异常", null, ErrorLevelEnum.SERVER_SYSTEM_ERR.getCode());
    public static BaseResp CLIENT_ERROR = new BaseResp("4000", "客户端异常", null, ErrorLevelEnum.CLIENT_ERR.getCode());
}
```

##### BasePo 统一持久层对象
BasePo此处也是空实现, 主要为了持久层基类统一, 可根据自己业务需要扩展实现

##### BaseDto 统一传输层对象, rpc传输模型继承即可

##### 其他:定义一些枚举,公用注解
BaseEnum基础枚举类, 其他枚举继承即可,其中扩展了valeOfEnum功能, 是将枚举value转换为枚举类型的