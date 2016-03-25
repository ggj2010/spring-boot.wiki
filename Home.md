# springbootdemo简介
第一次写github wiki 以后慢慢养成习惯吧。
## 配置
官网配置地址：[springboot-config](http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#boot-features-external-config)
**springboot提供了强大的配置功能，个人比较喜欢的新功能有**
1. 支持properties和yml两种方式进行配置，yml的方便谁用谁知道。
2.@ConfigurationProperties(prefix="db") 注解对属性值的获取。
举个例子，假如我们配置项配置了db.url=**,db.username=**,代码里面获取一般都是

`  @Value("${db.url}")
    private String url;
`

如果配置多或者配置的前缀多了的话，那么就很烦了，使用ConfigurationProperties的好处就是，我们可以定义一个@Component，用来获取所有的配置项内容。
`@Component
@Configuration
//属性的前缀
@ConfigurationProperties(prefix="db")
public class DBSettings {
    private String url;
    private String username;
    private String password;
//省略gettter setter
}`

## 日志
http://blog.csdn.net/ggjlvzjy/article/details/50972139