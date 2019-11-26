package com.beetl;

import java.util.Random;

import org.beetl.sql.core.Interceptor;
import org.beetl.sql.core.InterceptorContext;

public class BeetlInterceptor implements Interceptor{

	@Override
	public void before(InterceptorContext ctx) {
		String schema = "t100" + ((new Random().nextInt() % 2) + 1);
		String schemaInfo = "/*!mycat:schema=" + schema + " */ ";
		ctx.setSql( schemaInfo + ctx.getSql());
	}

	@Override
	public void after(InterceptorContext ctx) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void exception(InterceptorContext ctx, Exception ex) {
		// TODO Auto-generated method stub
		
	}

}
