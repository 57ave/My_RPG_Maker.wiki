# What is a Entity Component System

It's a special game engine : 
* A rapid solution to handle a large amount of entities
* Entities are index and contains Zero data
* Components are stocking all the data 
* Systems are executing all the logic

    ##

    Why is it so fast ?

    The ECS execute exactly the same code on different values, it help the processor to avoid some calculation 

    ##

    A Component is a small data set who aim only one feature (See example bellow)

    ``` C
    typedef struct health_s {
        int current_health;
        int max_health;
        int current_armor;
        int max_armor;
    } c_health_t;
    ```
    Here you can see the component health who only contain health and armor necessary data

    ## 
    
    A System is selecting the interest entity ( with the right component ) and execute action/interaction in three ways : 

    * Entities every n time
    * Entities depending of others entities
    * Entities depending of user action

## What data structure did we use


All our ECS depend on a table of sparse array and a table of index
   
* The table of index serve to refers at each entity
 
* Every sparse array contain a vector of components where the vector have the size of the total number of entities. If an entity hasn't a component in particular the data in the vector will be empty at index's entity.

    > Vector are special type of array who are stocking the size of every element, the total capacity, the last index of value and the table of generic data type ( This data structure allow the handling of empty value)


* The table has the size of the total number of components 


 


    



   
