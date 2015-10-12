# Welcome 

Hopefully this wiki will be useful for someone trying to learn D programming language and wanting to have their classes mimic their SQL database. This wiki provides documentation for the code and examples. If you are still confused or have general questions feel free to create an issue!

## Documentation

If you are looking for examples go to [examples_from_zetcode](https://github.com/marmy28/db_constraints/wiki/examples_from_zetcode1).
All of the other links on the side describe the code. There are examples in [KeyedItem](https://github.com/marmy28/db_constraints/wiki/keyeditem) and [KeyedCollection](https://github.com/marmy28/db_constraints/wiki/keyedcollection) as well.

## Contribution

Contributions are welcome. Feel free to fork and pull request!

## Limitations

 + The getter and setter should have the same name. The private member should have the same name as the getter and setter but starting with an underscore. Look at any of the examples on [the wiki](https://github.com/marmy28/db_constraints/wiki/examples_from_zetcode1) if this wording does not make sense.
 + You may only foreign key to the referenced class' clustered index. If you foreign key to id's and mark all your id's as primary keys then you do not need to worry about this.