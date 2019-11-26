package com.wym.mycatdemo;

import java.util.List;

import org.beetl.sql.core.ClasspathLoader;
import org.beetl.sql.core.ConnectionSource;
import org.beetl.sql.core.ConnectionSourceHelper;
import org.beetl.sql.core.Interceptor;
import org.beetl.sql.core.SQLLoader;
import org.beetl.sql.core.SQLManager;
import org.beetl.sql.core.UnderlinedNameConversion;
import org.beetl.sql.core.db.DBStyle;
import org.beetl.sql.core.db.MySqlStyle;
import org.beetl.sql.ext.DebugInterceptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

import com.beetl.BeetlInterceptor;
import com.wym.mycatdemo.model.User;

@Controller    // This means that this class is a Controller
@RequestMapping(path="/demo") // This means URL's start with /demo (after Application path)
public class MyController {
	
	@Autowired
	private DatasourceConfig cfg;
	
	
	@RequestMapping(path="/test")
	private void ttt() {
		
		
		ConnectionSource source = ConnectionSourceHelper.getSingle(cfg.dataSource());
		DBStyle mysql = new MySqlStyle();
		// sql语句放在classpagth的/sql 目录下
		SQLLoader loader = new ClasspathLoader("/sql");
		// 数据库命名跟java命名一样，所以采用DefaultNameConversion，还有一个是UnderlinedNameConversion，下划线风格的
		UnderlinedNameConversion nc = new  UnderlinedNameConversion();
		// 最后，创建一个SQLManager,DebugInterceptor 不是必须的，但可以通过它查看sql执行情况
		
		Interceptor[] interceptor = new Interceptor[1];
		interceptor[0] = new BeetlInterceptor();
		
		SQLManager sqlManager = new SQLManager(mysql,loader,source,nc, interceptor );
		
		
		
		List<User> lst = sqlManager.all( User.class);
		
		System.out.println( lst );

	}
	
	
	
}