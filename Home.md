# Why so serious?

To the normal Rails developer the approach I'm taking here may seem blatantly overengineered.
After all this is some sort of 'service layer' that was carefully avoided to be introduced to RoR.

The target audience for this library are developers building applications that are heavy on business logic. So apps with many users, with different roles, managing long living processes and using this software to make critical decisions.

When a client wants such a software there a few aspects that are really important to him - but he will most likely not ask for them if you ask him what the software you are to build for him is supposed to do.

Those aspects are:

 * Consistent Data
 * Traceability of changes
 * Good Usability

Rails is great because it's so opinionated. I can take a dogmatic Rails project some person I've never worked with built
The thing about Rails here is, that it does not offer any patterns on 



