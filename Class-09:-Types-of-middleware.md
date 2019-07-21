https://mongoosejs.com/docs/middleware.html

The 4 types of middleware for Mongoose are the document middleware, model middleware, aggregate middleware, and query middleware. Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.
* validate
* save
* remove
* init (note: init hooks are synchronous)

Query middleware is supported for the following Model and Query functions. In query middleware functions, this refers to the query.
* count
* deleteMany
* deleteOne
* find
* findOne
* findOneAndDelete
* findOneAndRemove
* findOneAndUpdate
* remove
* update
* updateOne
* updateMany

Aggregate middleware is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.
* aggregate

Model middleware is supported for the following model functions. In model middleware functions, this refers to the model.
* insertMany