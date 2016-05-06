# What is $http?

$http is an AngularJS service that uses the browser’s XMLHttpRequest object or JSONP
to communicate with a remote server via HTTP. Server-side communication is asynchronous
by nature, and $http is built with a deferred/promise API based on the $q
service. We’ll get into promises later in this chapter, but it’s important to know that
there’s an elegant mechanism in place to handle sequencing asynchronous activities.

# What are promises?

Here’s an illustration that makes promises a bit easier to visualize. Imagine you’re in a
restaurant where you walk up to the host and make a request for a table for you and
all your friends. The host takes your name and gives you a buzzer to hold. When a
table is ready, the buzzer will go off and you’ll know that you’re ready to be seated.
You’re not sitting near the door wringing your hands wondering if you’re going to get
seated, because you have the buzzer and it’s definitely going to go off sometime in the
future with the promise of a table.
 And here we are! A promise is much like that buzzer at the restaurant. When you
make a remote server call, a promise object is returned and patiently sits there until
it’s resolved and then performs whatever logic you desire. It’s an object with a promise
that it will be dealt with sometime in the future. 