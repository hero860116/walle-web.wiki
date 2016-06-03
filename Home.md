使用TDDL的步骤

step0
使用 python/php/ruby/c/c++ 等非java语言，请右拐 Corona-Quick-Start
使用JAVA语言，请继续。
step1
找你的DBA（可以问你的师兄自己团队的DBA是谁），分配数据库，配置appanme。
这个可以在idb自助完成，http://idb.alibaba-inc.com/ （idb相关问题可以加idb的群976925371询问）
step2
DBA分配好数据库后，在idb上完成建表操作。 （idb相关问题可以加idb的群976925371询问）
step3
(对于不拆分的应用->[就是通常说的单库单表应用]，可以跳过下文，参考TDataSource不拆分Quick Start)
idb的规则和tddl的规则不是一回事，所以还需要建立tddl用的规则。
tddl的规则一般使用prectrl来生成。
Prectrl日常地址：http://prectrl.alibaba.net/prectrl/index.htm
Prectrl预发/线上地址：http://prectrl.alibaba.com/prectrl/index.htm
如何使用Prectrl生成规则
step4
继续参考本篇的下部分内容，下面有java程序的例程。
Maven依赖

<dependency>
    <groupId>com.taobao.tddl</groupId>
    <artifactId>tddl-client</artifactId>
    <version>5.1.23-1</version>
</dependency>
TDDL推荐版本
mysql-connector-java驱动版本推荐大于[5.1.35]
例程

仅需要使用一个appname初始化TDataSource，就可以正常使用了。配置都已经放在了Diamond上面，用户无需关心。我们提供了一个appname供用户试用，appname:TDDL5_APP。
您亦可直接运行tddl-sample工程下的 DynamicConfigSample
import com.taobao.tddl.client.jdbc.TDataSource;

TDataSource ds = new TDataSource();
ds.setAppName("TDDL5_APP");
ds.setDynamicRule(true);
ds.init();

System.out.println("init done");
Connection conn = ds.getConnection();

// select all records
PreparedStatement ps = conn.prepareStatement("SELECT * FROM tddl_users");

ResultSet rs = ps.executeQuery();
while (rs.next()) {
    StringBuilder sb = new StringBuilder();
    int count = rs.getMetaData().getColumnCount();
    for (int i = 1; i <= count; i++) {
        String key = rs.getMetaData().getColumnLabel(i);
        Object val = rs.getObject(i);
        sb.append("[" + rs.getMetaData().getTableName(i) + "." + key + "->" + val + "]");
    }
    System.out.println(sb.toString());
}

rs.close();
ps.close();
conn.close();
System.out.println("query done");
Spring数据源

<bean id="ds" class="com.taobao.tddl.client.jdbc.TDataSource" init-method="init">
    <property name="appName" value="TDDL5_APP" />
    <property name="dynamicRule" value="true" />
</bean>
单库单表模式支持全链路压测

原本TGroupDataSource用户，需要接入全链路压测，需要使用TDataSource (因为涉及SQL中表名的动态替换，而TGroupDataSource没有进行SQL解析，所以必须要使用TDataSource)
请参考基于TDataSource的不拆分模式Quick Start：http://gitlab.alibaba-inc.com/middleware/tddl5-wiki/wikis/TDataSource-No-Sharding-Quick-Start
遇到TDDL初始化失败，连接失败等错误，请先参考 TDDL-Validator