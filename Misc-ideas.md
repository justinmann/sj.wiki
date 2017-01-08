# Array
```
array<t> (
	add(block'():t) {

	}

	map([outer] block'(t)) {
		newList : array<t>(length : length)

		for(0, length) {
			newList.set(_, block(items[_]))
		}

		newList
	}

	each([outer] block'(t)) {
		for(0, length) {
			block(items[_])
		}
	}

	findAndRun<j>(check : required#(t)bool, run : required#(t)j, default : required#()j) : j {	
		beginloop(counter, end - start)
		gotoifnot(block(items[counter]), continue) 
		exit(run(items[counter]))
@continue
		block(counter + start)	
		endloop(counter)
		exit(default())
	}
)
```
# Async Actor
```
stage : (
	find :# (queueId : required#int) {
		actors.find(queueId)
	}

	register :# (queueId : required#int, a : required#actor) {
		actors.add(queueId, a)
		scheduler.add(queueId, (taskData) {
			result: taskData.block()
			shareData.queue(taskData.callerQueueId, result)
		})
	}

	actors : hash<int, actor>()
)

actor :# (	
	queueId = 0
	op! :# (data : required#object)task {

	}

	send :# (data : required#object, result : empty#()object) {
		t: task(() {
			a : stage.find(queueId)
			a.run(data)
		}, result)
		scheduler.run()
		t
	}
) {
	if (queueId == 0) {
		queueId = asyncQueue.create()
		a : this
		scheduler.run(task(() {
			stage.register(queueId, a)
		}))
	}
}

-- usage

bob :# actor(
	run :# (data) {
		// process message
	}
) 

bob : bob()
bob.send(1, (result) {
	// process result
})
// or
bob!1
```
# Async Array
```
array :# <itemType>(
	asyncMap<resultType> :# (block : required#(itemType)resultType) # tasks<array<resultType>> {
		itemResult :# <resultType>(
			start : required#int
			items : required#array<resultType>
		)

		tasks : tasks<array<resultType>>, (
			items : length, 
			value : array<resultType>(length)
			done :# (value, result) {
				value.setarray(result.start, result.items)
			}
		)

		for(0, scheduler.idealTasks) (i) {
			start : i * length / scheduler.idealTasks
			end : (i + 1) * length / scheduler.idealTasks
			items : subarray(start, end)
			tasks.set(i, {			
				itemResult(start, items.map<resultType>(block))
			})
		}

		tasks
	}

	// block operation must be associative since this is not processed in order
	asyncCombine :# (block'(itemType, itemType)itemType) {
		tasks : tasks<itemType>, (
			items : length, 
			value : empty#itemType
			done : (value, result) {
				if (value == empty) {
					value = result
				} else {
					value = block(value, result)
				}
			}
		)

		for(0, scheduler.idealTasks) (i) {
			start : i * length / scheduler.idealTasks
			end : (i + 1) * length / scheduler.idealTasks
			items : subarray(start, end)
			tasks.set(i, {			
				items.reduce<itemType>(block)
			})
		}

		tasks		
	}
)
```
# Async System
```
// Must be implemented outside of language
 asyncQueue : (
	create :# (name : empty#?string)		// If name is passed, will find existing queue matching name
	queue :# (id : required#int, data : required#blob)
	dequeue :# (id : required#int):blob
	wait :# (ids : required#array<int>)
)

threads : (
	idealCount : 4	// Usually equal to number of cores
)
```
# Async Task
```
task<t#object> :# (
	block : required#()t
	done : empty#?(t)
	isDone = false
	value = empty#?object
	taskId = 0

	result :# () {
		// wait on lock
		if (!isDone) {
			scheduler.mainLoop(waitForTaskIds: [this.taskId])
		}
		// retrieve result & return
		value
	}
) {
	// put task on another thread
	taskId = scheduler.run(this)
	this
)

tasks<valueType, resultType> :# (
	taskIds = empty#?array<int>
	value = empty#?valueType
	done : empty#?(valueType, resultType)
	doneCount = 0

	add :# (block : required#()resultType) {
		// put task on another thread
		taskIds.add(scheduler.run(task(block, (result'resultType) {
			done(value, result)
			doneCount++
		})))
	}
	
	set :# (index : 0, block : required#()resultType) {
		// put task on another thread
		taskIds.set(index, scheduler.run(task(block, (result'resultType) {
			if (done != empty) {
				done(value, result)
			}
			doneCount++
		})))
	}

	result :# () {
		// wait on lock
		if (doneCount != taskIds.length) {
			scheduler.mainLoop(waitForAllTasks = true, waitForTaskIds = taskIds)
		}
		// retrieve result & return
		value
	}	
)

scheduler : (
	// global queue for all scheduled tasks
	sharedQueueId : asyncQueue.create('scheduler')
	// queue for handling responses on this thread
	resultQueueId : asyncQueue.create()
	queueIds : [sharedQueueId, resultQueueId]
	queues : hash<int, (object)>()
	nextId = 0
	pendingTasks : hash<int, task<>>()
	waitForAllTasks = false
	waitForTaskIds = empty#?<int>[]

	run :# (task : required#task<>, destQueueId : sharedQueueId) : int {
		taskId: nextId++
		pendingTasks.add(taskId, task)
		taskData: taskData(
			taskId: taskId,
			callerQueueId: resultQueueId,
			block: task.block
		)
		asyncQueue.queue(destQueueId, reflection.serialize(taskData))
		taskId
	}

	mainLoop :# (waitForAllTasks = false, waitForTaskIds = empty#?array<int>) {
		this.waitForAllTasks = waitForAllTasks
		this.waitForTaskIds = waitForTaskIds
		continue = true
		while(continue) {
			queueId: asyncQueue.wait(queueIds)
			data: reflection.deserialize(asyncQueue.dequeue(queueId))			
			block: queues.find(queueId)
			continue:= block(data)
		}
	}

	add :# (queueId : 0, block : empty#(object)) {
		queueIds.add(queueId)
		queues.add(queueId, block)
	}

	taskResult :# (
		taskId : 0
		value : empty#object
	)

	taskData :# (
		taskId : 0
		callerQueueId : 0
		block : empty#()object
	)
) {
	add(resultQueueId, (result) {
		task : pendingTasks.get(result.taskId)
		task.value = result.value
		task.done(result.value)
		pendingTasks.remove(result.taskId)

		if (waitForTaskIds != empty && waitForTaskIds.contains(result.taskId)) {
			if (waitForAllTasks) {
				waitForTaskIds.remove(result.taskId)
				waitForTaskIds.length != 0
			}
		} {
			true
		}	
	})

	add(sharedQueueId, (taskData) {
		result : taskResult(
			taskId : taskData.taskId
			value : taskData.block()
		)
		// get queueid for t.callerThreadId
		shareData.queue(taskData.callerQueueId, result)
		true
	})
}

-- Usage
t : task({
	// do something slow
}, (result) {
	// handle result
})

// wait for task to complete
r : t.result
```
# Property
```
prop :# <valueType> (
	v = required#valueType

	get :# ()#valueType {
		v
	}

	set :# (value#valueType) {
		v = value
		listeners.each() {
			_(parent.parent, v)
		}
	}

	listeners : array<(object, object)>()
)

classA :# (
	name : prop<int>(0)
	
	// override the set operation for validation
	date : prop<time>(
		v = empty#time,
		set :# (value#valueType) {
			if (value < today)
				throw "error"
			base
		}
	)

	// override the get & set and store the value somewhere else
	age : prop<time>(
		v = empty#time,
		get :# () {
			parent.parent.date.get() - time.now()
		}
		set :# (value#valueType) {
			parent.parent.date.set(value + time.now())
		}
	)
)

a : classA()
a.listeners.push((class, value) {
	// track when prop changes
})
a.name.set(1)
b : a.name.get()
```
# Server
```
server: rest(
	routes: [
		route(
			method: 'GET'
			path: 'person/{personId'long}'
			callback: logic.person.get
		)
	]
)

model: (
	person(
		name: empty'string
	)
)

logic: (
	person: (
		get(personId'long):person {
			db.connect((connection) {
				connection.select(
					sql: 'SELECT * FROM person WHERE id={id}',
					params: ( 'id': person )
				).single().map {
					model.person(
						name: _.'name'
					)
				}
			})
		}
	)
)

-- database
db: (
	connection(
		select(sql'string, params'map<string, object>):stream<row> {

		}		
	)

	connect(callback'block<connection>) {

	}
)



-- route parsing
route(
	method : empty'string
	path : empty'string
	callback : empty'ref block
	regex : empty'regex
	pathParameters : map<string, type>
) {
	regex : regex(path)
}

rest(
	routes: []
) {
	http.request = (request) {
		route: routes.find({
			_.method == request.method &&
			_.regex.match(request.path)
		})

		if (route != null) {
			valuesAsString: route.regex.value(request.path)
			valuesAsType: valuesAsString.mapValue {
				type: route.pathParameters.get(_.key)
				type.convert(_.value)
			}
			callback.call(valuesAsType)
		}
	}
}
```
# UI
```
-- model.sj
model : (
	person(
		name = empty'string
	)

	people = list<person>()
) {
	people.add(person(name = 'Bob'))
	people.add(person(name = 'Sue'))
}

-- view.sj
button (
	title = empty'string
) 

home : repeater<person, panel> {
	data ~ model.people
	template = {
		panel [
			button (
				title ~ _.name		// one-way bind   like this bind(this, field(this.title), _, field(_.name))
			)
			edit (
				text ~~ _.name		// two-way binding
			)
		]
	}
}

-- main.sj
window (
	view = home()
)


bind(destObject'ref object, destField'ref field, srcObject'ref object, srcField'ref field) {
	destField.set(destObject, srcField.get(srcObject))
	destObject.changes.add((field, newValue) {
		if (field == srcField) {
			destField.set(destObject, newValue)
		}
	})
}


repeater<dataType, viewType> (
	data'list<dataType>
	template'(dataType)'viewType
) {
	
}
```