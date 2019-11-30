> `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mycat:server SYSTEM "server.dtd">
<mycat:server xmlns:mycat="http://io.mycat/">
        <system>
				<property name="nonePasswordLogin">0</property>
				<property name="useHandshakeV10">1</property>
				<property name="useSqlStat">0</property>
				<property name="useGlobleTableCheck">0</property>
				<property name="sequnceHandlerType">2</property>
				<property name="subqueryRelationshipCheck">false</property>
				<property name="processorBufferPoolType">0</property>
                <property name="handleDistributedTransactions">0</property>
                <property name="useOffHeapForMerge">1</property>
				<property name="memoryPageSize">64k</property>
                <property name="spillsFileBufferSize">1k</property>
                <property name="useStreamOutput">0</property>
                <property name="systemReserveMemorySize">384m</property>
                <property name="useZKSwitch">false</property>
                <property name="strictTxIsolation">false</property>
                <property name="useZKSwitch">true</property>
        </system>
        <user name="root" defaultAccount="true">
                <property name="password">123456</property>
                <property name="schemas">t1001,t1002</property>
        </user>

        <user name="user">
                <property name="password">user</property>
                <property name="schemas">t1001,t1002</property>
                <property name="readOnly">false</property>
        </user>
</mycat:server>


<?xml version="1.0"?>
<!DOCTYPE mycat:schema SYSTEM "schema.dtd">
<mycat:schema xmlns:mycat="http://io.mycat/">
	
	
	<schema name="t1001" checkSQLschema="false" sqlMaxLimit="100">
		<table name="user,user_order" dataNode="dn_001" />
	</schema>
	
	<schema name="t1002" checkSQLschema="false" sqlMaxLimit="100">
		<table name="user,user_order"  dataNode="dn_002" />
	</schema>
	
	
	<dataNode name="dn_001" dataHost="g1host" database="db_001" />
	<dataNode name="dn_002" dataHost="g1host" database="db_002" />
	
	
	<dataHost name="g1host" maxCon="1000" minCon="10" balance="0"
			  writeType="0" dbType="mysql" dbDriver="native" switchType="1"  slaveThreshold="100">
		<heartbeat>select user()</heartbeat>
		<!-- can have multi write hosts -->
		<writeHost host="hostM1" url="127.0.0.1:3306" user="root"
				   password="123456">
		</writeHost>
	</dataHost>
	
</mycat:schema>
`