SJ has a special operator ^ that means this is an anonymous function that should be run immediately:
```
logger: ^(
	info(s:'string)
	error(s:'string)
) { this }

logger.info("hi")
```

This operator is also handy for creating namespace like behavior:
```
com: ^(
	sj: ^(
		logger: ^(
			info(s: 'string)
		) { this }
	) { this }
) { this } 

com.sj.logger.info("hi")
```