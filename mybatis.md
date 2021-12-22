#  mybatis框架：
               简介：是一个ORM框架、也就是对象关系映射框架，什么意思呢？意思就是mybatis通过反射通过配置文件与帮我们创建了一个数据层的实现类对象，
                     并且，在这个实现类对象中进行数据的操作，简单来说mybatis就是简化数据层操作的一个框架，它的主要功能有，帮我们创建数据层的实现
                     类对象，连接数据库以及简化sql语句的编写等功能，极大的方便了我们对数据层的操作步骤，让我们将代码编写更专注在逻辑层上。同时也
                     弥补了JDBC的不足之处。


**要学习mybatis，就得先了解它的两个配置文件的作用和使用，因为最主要的就是这两个配置文件：1.mapper.xml   2.mybatis.xml**

##  mapper.xml配置文件：

**1.语句标签：**

        查询：<select>
        添加：<insert>
        修改：<update>
        删除：<delete>

**2.resultMap结果映射(重要)**

            此结果映射主要是应用在查询操作上面，其作用可以是javabean与数据库中的字段相匹配，避免出现因不匹配而出现的错误。
            id：指定名字，方便其他标签进行引用
            type：使用哪一个Javabean跟数据库的字段进行匹配

            标签：  <id>        指定主键进行匹配
                    <result>    其他字段进行匹配

            示例：<resultMap id="customerMap" type="com.bjpowernode.javabean.Customer">
                  <id property="id" column="cid"/>
                  <result property="cname" column="cname"/>
                  </resultMap>
                   
                  引用： <select id="findAll" resultMap="customerMap">

                  id标签指定解析主键  property属性：指定对应javabean的属性名   colunm属性指定查询结果的字段名

**3.#与$**    
           
          这是对sql语句进行操作的符号

              #：表示可以进行预编译
              $: 不能进行预编译

              从使用角度：这两种符号没有区别
              隐患：$可能会出现sql注入的隐患

           示例：  insert into customer
                  values (#{id}, #{name}, #{gender},
                  #{birthday}, #{tellphone}, #{email},                  insert into customer values (?, ?, ?, ?, ?, ?, ?) 
                    #{description}) 

                               
                  values (#{id}, ${name}, #{gender},                    insert into customer values (?, 笑话, ?, ?, ?, ?, ?) 

**4.sql片段**

              就是将重复的sql语句封装到片段中，然后sql语句直接引用就可以了
           
               示例： <sql id="BaseList">  cid, cname, cage</sql>    封装的语句

                        <include refid="BaseList"/>                  在语句中引用的方法

**5.模糊查询**

              方案一：使用${}（不推荐使用）                     WHERE cname LIKE '%${name}%'
              方案二：使用bind标签(比较麻烦)                    <bind name="nameLike" value="new String('%'+name+'%')"/>     WHERE cname LIKE #{nameLike}
              方案三：使用cancat函数(推荐的写法)                WHERE cname LIKE CONCAT("%", #{name}, "%")

**6.多个参数问题**

              如果多个参数是javabean类型：mybatis也不知道将哪一个javabean的属性取出为哪一个占位符赋值
              解决方案：告诉mybatis哪一个参数对应哪一个占位符，则所有的问题都解决了
                            解决方案1：使用argX            X表示顺序的数字,x从0开始取        比如：SELECT * FROM 表名WHERE id = #{arg1} AND name= #{arg0}
                            解决方案2：使用paramX          X表示顺序，X从1开始取
                            解决方案3：使用@Param注解      List<Customer> findLike2(@Param("name") String name, @Param("age") Integer age);

**7.分页查询**

             插件：PageHelper 完成分页查询
                       使用PageHelper的步骤： 1.导包   网上直接查找
                                             2.在核心配置文件引入插件   
                                                             <!--分页插件-->
                                                <plugins>
                                                      <plugin interceptor="com.github.pagehelper.PageInterceptor"/>
                                                </plugins>
                                              3.使用该分页插件的功能
                                                          PageHelper.startPage(2, 3); 直接在逻辑层，在调用查询方法时，将此方法放在调用之前，
                                                          并指定页数和每页的条数

                                      
                 

