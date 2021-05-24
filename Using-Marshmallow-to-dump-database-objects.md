There are three options when it comes to dealing with database objects.

1. We could use the data model directly.
2. We can use a named tuple.
3. We can dump the data model with Marshmallow into a dictionary

To keep the codebase clean and easily maintained, models should only
be used when interacting with a database. This immediately eliminates
option 1 because we do not want to pass a direct database object reference
to actions.

Named tuples are great to work with in the sense that accessing the data is intuitive, like so:
`tuple.attribute`. My complaint with it is that it still doesn't solve the serialization issue
of converting the tuple into a json format. To do that, we would need to write a custom serializer
for every named tuple, on top of maintaining a database model and a named tuple class.

Option 3 is the best option in my opinion because Marshmallow provides quite a bit of functionality. 
It has the same drawback as named tuples in that we would have to maintain a separate schema class, however
it isn't a duplication of the model's fields, just the content needed for serialization.

Its main benefits are:

1. Marshmallow uses the model directly
2. Marshmallow allows for us to select arbitrary attributes from the schema
3. Marshmallow allows for easy inclusion and exclusion of attributes by default
4. Marshmallow supports nested fields and managing the serialization of the objects recursively

Marshmallow allows for a clean separation between the representation of the object in the database
and the actual object in the database. The dictionary returned is mutable, but the changes will not
be reflected in the persistent database. 


## Conclusion

I think that Marshmallow is the best choice here because it gives us powerful customization without
requiring us to implement anything other than a basic schema class and models, which we already need.
