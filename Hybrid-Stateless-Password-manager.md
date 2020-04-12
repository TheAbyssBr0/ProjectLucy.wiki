## The idea:
Stateless password managers take advantage of pure functions to generate unique passwords based on the input user data (e.g. username, master password, PIN, and web page name).

## The advantage:
Stateless password managers don't rely on storing information regarding passwords making them impenetrable by a one-time breach of the host machine.  
They can also retrieve passwords on different devices without having a central database or communicating with each other.

## The disadvantage:
Not very novice-user-friendly. A loss of information of the input for the pure function that generates the password will result in the loss of the password.

## Our vision:
Create a hybrid solution that can store some necessary information if the user wants it and the host machine is secure enough from a break-in.  
<br/>
A layer of abstraction that brings a familiar interface for the user. The traditional username/password (with added PIN requirement) is used to access the password generating feature. This results in the user having to remember less things in order to use this program.