You can create values in the global namespace using the same name as the class, like this:
```
logger(
	info(s:'string)
	error(s:'string)
) { this }

logger : logger()

logger.info("hi")
```