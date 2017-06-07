Welcome to the JDeferred wiki!
# Contents
* Dependencies
* What is a Deferred-Object and what a promise?
* Examples
* Simple promises 
* Promise Filtering 
* Pipes
* Deferred Manager
* Deferred Manager With Executorservice

**Dependencies**

Using Maven here, we simply need to add one dependency for jdeferred-core to our pom.xml:

<dependency>

	<groupId>org.jdeferred</groupId>

	<artifactId>jdeferred-core</artifactId>

	<version>1.2.4</version>

</dependency>

# What is a Deferred-Object and what a Promise?
A Promise is used for deferred and asynchronous computations and, similar to Java’s native Future object, represents the result of an operation that has not been completed yet.

Pending, Rejected and Fulfilled are the three valid states for a Promise and for each state, event handlers may be attached and Promises may be chained.

In the terminology of this library, Promises are immutable versions of Deferred Objects. As the Deferred Object grants access to the resolve and reject methods, most library code should return a Promise so that users do not mess around with the internals here.

# Example Classes

To demonstrate the usage of JDeferred here I have written two sample classes that hold an inner instance of Deferred and report changes of their state (progress, fail, completion ..) to this instance.

In addition they provide a getter to access the specific promise. The promise itself is immutable, the deferred is not, so we should be careful not to pass the deferred object around.

The design of the following examples classes is quite bad (mutable state, state handling, thread-safety etc..) but should be sufficient for this tutorial to demonstrate JDeferred :)

**Multiplier**
Our first class simply multiplies a given number a designated number of times.

Each round when the number is multiplied again, the state of the deferred object is updated with information about the progress (completion in %).

package com.nagilla.tutorial;
 
import org.jdeferred.Deferred;

import org.jdeferred.Promise;

import org.jdeferred.impl.DeferredObject;
 
public class Multiplier 
{
	private final long factor;
	
        private final Deferred<Long, Long, String> deferred = new DeferredObject<>();
 
	public Multiplier(long factor) {
		this.factor = factor;
	}
 
	public long multiplyNTimes(int rounds) {
		long result = 1;
		for (int i = 1; i <= rounds; i++) {
			deferred.notify("status: " + (i * 100 / rounds) + "%");
			result *= factor;
		}
		deferred.resolve(result);
		return result;
	}
 
	public Promise<Long, Long, String> promise() {
		return deferred.promise();
	}
}

