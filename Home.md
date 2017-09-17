# Why so serious?

To the normal Rails developer the approach I'm taking here may seem blatantly overengineered.
After all this is some sort of 'service layer' that was carefully avoided to be introduced to RoR.

The target audience for this library are developers building applications that are heavy on business logic. So apps with many users, with different roles, managing long living processes and using this software to make critical decisions.

When a client wants such a software there a few aspects that are really important to him - but he will most likely not ask for them if you ask him what the software you are to build for him is supposed to do.

Those aspects are:

 * Consistent Data
 * Consequent enforcement of authorisation rules
 * Good Usability
 * Traceability of changes

Rails is great because it's so opinionated. I can take a dogmatic Rails project that some person I've never worked with built - and I'll be able to add features and bring them to production within hours!

But those opinions are limited to a very basic set of aspects - and those named above are not among them.

There are two especially mean things about these 'aspects' compared to other missing features

  * they are expensive to introduce later on: typically you will have to touch every controller action
  * errors to those aspects are especially annoying to debug (inconsistent data)
  * they can cause support workloads to your developers that consume large portions of their time (user called and asked why he can not do that thing he still was able to do yesterday)

## So how are these aspects commonly solved?

### Consistency

Using the ACID properties of relational databases has always been a luxury only few RoR allowed themselves.
It's easy to get away with in the beginning and becomes an exponential PITA when you're facing it on a big scale in a legacy application.

If a controller action is supposed to created a complex hierarchy of models and there is an exception raised in the middle of that process, this can lead to some pretty nasty mess in the DB.

The common way to circumvent this is to wrap this action into a transaction - It's a simple move, and the experienced developer will 'just know' when it's the right time to do it

### Authorisation

There are several solutions on the gem market for that. One of them I worked bit is cancancan.
It supplies some technical measures but even after years of usage I'm still not sure I'm using it right.
A part of this insecurity is that it feels really messy to end up with all the declarations in on huge file (ability.rb)

### Good usability

I only want to focus on one specific aspect of usability related to authorisation.
In an application with different roles and complex business roles it is not unusual that some operations may not be available on certain objects, to certain roles or at certain times.
The naive developer will just hide the links/buttons to those actions.
Especially if there can be multiple reasons why an operation is not available this can lead an expensive support trap. 

If it's not obvious to the user why he can't do that operation to X that he yesterday still was able to perform on Y he will contact support. If there is no indication in the GUI support has to ask an developer - that will have 'to look into the db' to figure that out.

That is an expensive pattern that you want to avoid. I don't know of any gem supporting you with that. So it comes down to individual excellence of the developer to come up with something from case to case.

### Tracebility

Rails comes with those great `created_at` and `updated_at` - and there some Gems which will give you even an `updated_by`.
That's a good start, but will in no serious environment be enough if someone has to investigate on how certain states of the data came to be.
Also those are mainly row based.  

## The Action class

With [serious_business](https://github.com/axelerator/serious_business) I'm indeed introducing a thin service layer to address those issues and encourage consistent handling of them.

To be able to do so business logic has to be expressed as a method of a designated object.
By doing so I'm able to address the above issues as follows:

### Consistency

The method containing the business logic code will not be called directly.
This way we can always automatically wrap it a transaction.

### Authorisation

Guards restricting the availability of the action to the user can be declaratively specified along side the actual action.
Again by not executing the business action through the specified method directly evaluation can be done transparently.
There is no need of declaring or calling additional authorisation methods from the controller.
Further the action can be executed from multiple controllers, without having to worry about or share authorization code.

### Good Usability

This locality of the guards and the business logic makes it trivial for the developer to see and specify when an action is available.
By having the developer specify a unique key with each guard it's also possible to generate user-readable descriptions via the i18n mechanism, when an action is not available.

### Traceability of changes

The question of the client *'how can we see who did what and when?'* typically occurs not in the first lifecycle phase of a product.
Since each type has it's each class it's also simple to assign a human readable name to that.
And since action objects are also designed as active_record objects you also automatically get a history of executed actions in the database. 








