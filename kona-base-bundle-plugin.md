### 功能介绍
bundle-plugin主要作用是帮助我们把错误码配置文件生成错误码文件 并且配合Spring的MessageSourceAccessor 可以自动获取错误码和错误信息

### 如何使用到业务系统
* 在pom.xml中配置插件
```xml
    <build>
        <plugins>
            <plugin>
                <groupId>com.kona</groupId>
                <artifactId>kona-base-bundle-plugin</artifactId>
                <version>2.0-SNAPSHOT</version>
                <configuration>
                    <codeHead>${bundle.codeHead}</codeHead>
                    <targetClass>${bundle.targetClass}</targetClass>
                    <bundleFile>./src/main/resources/message.properties</bundleFile>
                    <parentPath>${project.basedir}/src/main/java/</parentPath>
                </configuration>

                <executions>
                    <execution>
                        <goals>
                            <goal>bundle</goal>
                        </goals>
                        <phase>install</phase>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```
* <codeHead>: 表示自己业务系统的错误码头前缀,可以配置为空 eg:SF
* <targetClass>: 生成错误码类的全路径, eg: com.kona.framework.common.bundle.MessageCode, 将来会自动生成该类文件
* <bundleFile>: 我们的错误码配置文件路径, eg: ./src/main/resources/message.properties, 我们的message.properties信息为以下:(如果使用了kona-base-lib) 中的Exception处理异常的话 {0}, 可以被异常后的第一个参数代替,下面有案例说明
```properties
000000=处理成功！
999999=系统处理异常！：{0}
```
* 运行kona-base-bundle插件,生成了配置类信息
```java
/** 
 * Message Source Codes 
 * <p> !!!此类自动生成，请勿手动修改!!! </p> 
 * 
 * @author AutoGen 
 */
public class MessageCode { 
 
	/** 
 	 * [SF8888] - 异常测试 
 	 */
	 public static final String SF8888 = "8888"; 
 
	/** 
 	 * [SF000000] - 处理成功！ 
 	 */
	 public static final String SF000000 = "000000"; 
 
	/** 
 	 * [SF999999] - 系统处理异常！：{0} 
 	 */
	 public static final String SF999999 = "999999"; 
 
} 
```
* 我们还需要在自己的业务系统中添加spring MessageSourceAccessor Bean的配置信息:(setBasenames 指定了我们配置文件的位置和名称)
```java
@Configuration
public class MessageSourceConfiguration {

    @Bean
    public MessageSourceAccessor messageSourceAccessor(){
        ReloadableResourceBundleMessageSource resourceBundleMessageSource = new ReloadableResourceBundleMessageSource();
        resourceBundleMessageSource.setUseCodeAsDefaultMessage(true);
        resourceBundleMessageSource.setAlwaysUseMessageFormat(true);
        resourceBundleMessageSource.setBasenames("classpath:/message");
        resourceBundleMessageSource.setDefaultEncoding("UTF-8");
        return new MessageSourceAccessor(resourceBundleMessageSource);
    }
}

```
* 使用: 
1.自己注入Spring的MessageSourceAccessor
```java
    @Autowired
    private MessageSourceAccessor msg;

    @GetMapping("/err")
    public BaseResp testEx() {
        throw new ClientException(MessageCode.SB5000, msg.getMessage(MessageCode.SB5000), new String[]{"hah"});
    }
```
2.使用kona-base-model中的公共BaseService
```java
    @Autowired
    private MessageSourceAccessor messageSourceAccessor;

    @GetMapping("/err")
    public BaseResp testEx() {
        throw new ClientException(MessageCode.SB5000, msg.getMessage(MessageCode.SB5000), new String[]{"hah"});
    }
```
3.测试观察访问
```json
{"code":"5000","msg":"系统处理异常！：hah","data":null,"errorLevel":"0"}
```

