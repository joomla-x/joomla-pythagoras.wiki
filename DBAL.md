# Use of database abstraction layer

## Decision

Our intention is to use a DBAL. We will investigate using Doctrine 2’s database abstraction 
layer. We are not going to put an abstraction layer in front of the DBAL. 

## Reason

The DBAL allows us to target all of its supported database types without having to write queries 
specifically for the database type. It supports testing by making database mocking easy to 
accomplish. 
 
Its performance is near to what we can do by manually optimising queries and generally better 
than our under­optimised queries, something we have in common occurrence in Joomla!. In 
case a developer needs to use native queries, for example to get the best out of performance 
optimisation, the DBAL does allow them to do that and even lets them know the database type 
to target it with the correct query format. 
 
Finally, the DBAL has data importers and exporters that work which can create and update both 
the schema and the data of the database. 
 
We are not going to put an abstraction in front of the DBAL because of performance reasons 
and because it has no added value. 

## References

  - [Doctrine 2 DBAL Code](https://github.com/doctrine/dbal/)
  - [Doctrine 2 DBAL Docs](http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/)
   