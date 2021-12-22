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

**8.新增自增长**

                 就是在建表时，对表id设置了自增长的时候，就用此属性，一般用在插入操作                 
                 <insert id="addCustomer" useGeneratedKeys="true" keyProperty="id" keyColumn="cid">
                  
                   使用useGeneratedKeys="true" 表示使用mybatis的新增自增长
                    keyProperty:自定当前参数(javabean类型) 指定的属性
                    keyColunm: 指定表中自增长的主键的名称
                           效果：Mybatis会将表中自增长的主键的值 自动赋值给 当前参数(javabean)指定名称的属性

**9.动态sql**

                 动态sql的作用则就是，在写sql语句时会设置某些条件，那么动态sql的作用就是对这些条件进行判断，如果成立则将条件加上，不成立则不加这个条件
                 动态sql一般是由以下四个标签组成
                        1.where标签 
                             如果一个条件都没有 则生成SQL语句中就没有 WHERE
                             如果至少有一个条件成立  则生成的SQL语句中就有WHERE
                             如果不是第一个条件，则保留AND   如果是第一个条件则不使用AND
                        2.if标签
                              如果test属性的值表示条件不成立，则生成的SQL语句中就不会有if标签中的sql语句
                              如果test属性的值表示的条件成立，则生成的SQL语句中会拼接上if标签中的sql语句
                        3.foreach标签
                              使用场景：批量的删除...
                                    <foreach collection="ages" open="(" item="age" separator="," close=")">
                                       collection属性：指定被遍历的集合
                                         open属性：指定在遍历之前 先拼接指定的字符串
                                         item属性：指定遍历出来看的元素的名称，一般会将该名称在foreach标签内使用，表示需要将遍历出来的元素拼接到sql语句中
                                         separator属性：指定拼接了每一个元素的值后使用的分隔符
                                         close属性：指定遍历结束后再拼接一个指定的字符串
                        4.set标签
                               帮我们动态的添加 SET 关键字
                               帮我们动态将最后一个更新的内容后的逗号去掉

**10.多表查询**

                     处理一对一关系
                          方案一：使用别名的方式     就是某个同学属于哪个教室
                          方案二：使用resultMap ，修改Student的属性      可以进行一次查询或多次查询
                     处理一对多关系
                          直接修改class属性     也可以进行一次查询或者多次查询

## mybatis.xml

                   此处讲的是核心配置文件的配置相关的内容，是定死的内容，只需要套模板就行了
                      1.对数据源进行配置，可以选择接入配置文件的方式，也可以直接使用mybatis为我们直接提供的连接池
                      2.配置别名，mapper可以直接使用
                      3.配置日志，可以用来debug使用，方便查询bug
                      4.将mapper.xml导入核心配置文件，mybatis将会帮我们进行管理

**以上就是mybatis中的重要知识，总结就是，mapper.xml是帮助数据层创建实现类对象的并操作数据，而核心配置文件则是对创建出来的实现类对象进行管理的，然后进行数据的访问配置完了之后，还涉及的就是怎样将利用数据层，将数据库中的数据给读取出来呢？**
     
      这里读取数据就需要利用反射的只是来读取了，当然，这个读取的方法mybatis已经帮我们封装好了，直接用就行了
      1.先读取核心配置文件
      2.然后用工厂构建者模式构建出，获取出了sqlsession对象，相当于mybatis的一次会话
      3.然后构建出的sqlsession对象又获取了实现类对象
       注：获取实现类对象之后调用方法，并执行必须要将事务进行提交，   SqlSession sqlSession = factory.openSession(true);  true是自动提交  false是手动提交
      4.然后由实现类对象，来调取方法，这样就将数据给取出来了
      具体实现代码，在学习笔记里面
      除此之外还有一种用指令的方式去获取数据，就是在调用的方法中直接指定数据层的全路径名，然后指定参数，就可以取得数据了
      