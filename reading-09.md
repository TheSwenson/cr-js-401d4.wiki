Query middleware is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

-count
-deleteMany
-deleteOne
-find
-findOne
-findOneAndDelete
-findOneAndRemove
-findOneAndUpdate
-remove
-update
-updateOne
-updateMany

Middleware are useful for atomizing model logic. Here are some other ideas:

-complex validation
-removing dependent documents
-asynchronous defaults
-asynchronous tasks that a certain action triggers