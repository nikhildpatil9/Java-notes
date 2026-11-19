okay imagine a scenario you're driving your car and suddenly your car broke down
0:28
and then you don't know what to do your card is not starting so you call the service center the service center guy came after around
0:35
two hours and that took around five or ten minutes to fix your car and they handed over the car key to you
0:41
and you happily drove away this is scenario number one so now imagine another scenario
0:46
you're driving in your car and your car broke down you suddenly see that your engine is not starting
0:52
so you get down of your car you open the car up on it and you found out that there is some issues in the engine and it's basically
0:59
some heating issue so you let the car cool down for five minutes so basically you know what the
1:04
issue is so you waited for five minutes then you did some fix and everything is sorted out within 10 minutes
1:10
then happily you started your car and you drove away so this is the scenario number two so
1:16
obviously this is the same thing we are going to do today till now whatever we are doing with the spring framework
1:22
we are basically running it in default configuration and in autopilot so right now we'll try to take control
1:28
and we're gonna see the framework in in much deeper we'll try to understand each and every component of spring
1:35
framework the internal stuff will go and will debug and we'll find out how to basically configure and customize
1:42
different component and spring framework and basically we'll learn a whole lot of internal
1:47
thing and right now we're gonna take control and we're gonna start it plug and play different spring components that we'll
1:54
be creating and we'll be customizing that particular stuff so it's gonna be a whole lot of fun and
2:00
uh from now on you'll try understanding the framework in much much deeper so this is what coming
2:06
up this is the episode number i don't know the last time um i have published a video of spring
2:13
security internal and architecture part one so this is the spring security internal and architecture
2:19
part two and this is the most important video of this particular
2:24
series my name is avilas you are watching selenium express without wasting any time let's get
2:30
started with this particular video
2:38
[Music]
2:45
[Music]
3:02
alright so before we go further let me tell you the contents that we'll be learning in this particular episode well as i
3:09
said it's gonna be a long episode it's gonna having around eight hours of content that means it's gonna be eight
3:15
hours of videos obviously eight hours means you're gonna you're gonna watch one hour
3:21
at a time so it's gonna be eight different episodes that you'll be learning and it's gonna be pretty much easy to follow
3:27
and you don't have to follow it in one shot you have to take your own time maybe i'm gonna tell you take around 10
3:33
days and 12 days to complete all these things because a few things is gonna be a little bit of heavy lifting
3:38
and maybe it's gonna take a little bit of time to grasp everything and what you have to do you
3:44
have to just imitate me i never say that uh imitate me or do something just like that but for this video as i'll be doing a
3:51
lot of debugging for beginners only i'm not i'm saying this i'm not telling it to any of the experienced uh guy
3:57
i'm just telling it to beginners maybe if the if the things are getting a little confused after the video number five or video number six
4:04
of this particular series maybe you just try to see what i'm trying to do okay do not give up let me know if you
4:10
have any issues i will be helping you or put that issue in the comment section a lot of people are there a lot of good
4:16
and candid people are there and they will be helping you in the video commentation and i'll be personally looking into that
4:22
well before we go further let me tell you about the contents that you'll be learning in this particular video the first thing that we'll be learning
4:28
customizing our own user detail service so far we have been using the framework
4:34
user detail service implementation for an example of in-memory user detail service jdbc
4:40
user digital service that we have used earlier but right now we're gonna take control and we'll be creating our own user
4:47
detail service that's a good thing right and obviously you will be needing these things in your real time
4:53
the next thing we will be creating our own filter we'll be learning to create our own
4:58
filter and to tag it with the spring security filter chain we'll learn more about filters in a
5:03
following video which is going to come off next but in this video you'll be learning a little bit about the filters
5:10
as well not a little bit you'll have some good amount of hold on filters if you're going to watch this particular
5:16
video as well the next thing that you'll be learning to create your custom authentication
5:21
provider i'll be creating your custom authentication provider uh you know what are the different kinds of
5:27
authentication you can do i have told you right you can do authentication by using username password you can do authentication by
5:33
using your thumb impression you can use authentication by using your face you can use authentication by giving otp
5:41
how to set up those things okay maybe the basic and foundational idea you'll be getting over here
5:46
and we'll be setting up some of our own authentication providers okay and the next thing you'll be
5:51
learning the flow the spring security flow which is very very important in future whenever you'll be
5:57
creating something of your own or whenever you'll be i mean setting up spring security component for a particular organization this is
6:04
very very important to understand how this framework works and how the spring security framework works
6:09
and obviously i have taken time to make you understand that i have done that with debugging i have
6:15
spent a lot of times to explain very very simple things so maybe if you are a fresher i i as a as i have
6:22
told you my first targeted audience are the freshers so if you are a pretty beginner
6:28
to spring security uh you know maybe it's not going to bore you you're going to enjoy it because you
6:33
know obviously i'm gonna take time and obviously i'm gonna i'm gonna recommend you whenever i do
6:38
something you do the same thing at the same same time so let's say if i'm debugging a particular class you start debugging the
6:45
particular class in the same time okay in this episode you won't be seeing i will be coding a lot maybe i'll be
6:52
coding 60 i'll be debugging 40 so you have to make sure you are also debugging
6:57
and also for the experienced people as i said this course has no bar i have designed this course for anyone
7:03
who is trying to learn spring security maybe you know you know the best which part to see
7:08
which part to skip if you are saying sometime i'm trying to explain i i'm trying to explain how to debug
7:14
things or i'm trying to explain a very simple component maybe a very simple method you can skip
7:19
that particular part and let the beginner watch that part and you can go to the next part and can start learning about the concept
7:26
that i'll be teaching on spring security very important stuffs tagged with this particular video also i have given some
7:32
of the effect use the general effect used uh that they have asked in interviews and also what what people most often ask
7:40
me i have also tagged those things in the end of the video i hope this is gonna be a complete package
7:46
and it's gonna really take time a little bit of time to understand and everything if a lot of things are not
7:52
making sense in the first shot do not even worry whenever i start a learning spring security framework
Video Map
7:57
for the first time right i i remember like you know i have gone through a lot of different challenges i have not
8:04
found a lot of different things available on internet at that time so i gather resources by talking to my
8:10
colleagues talking to my clients talking to my seniors my juniors right i started learning from everyone
8:16
and i i remember back in those days you know it was a hard uh it it is actually given me a hard time
8:24
right to grasp everything but right now i'm putting everything into one particular video so that you guys can take your own time
8:30
maybe maybe if something is not making sense immediately start coding the same thing start
8:36
debugging the same thing if you are not able to understand something open your own computer try to see what this guy is trying to
8:42
make you understand with right open that class and see the code and of course you will be able to understand this
8:48
there is no bar like you know you have to be an intermediate or beginner or refresher
8:54
or you have to have some experience to watch this particular video okay based on your experience you are
9:00
free to do whatever you want to do with this particular video okay but don't copy this video and post
9:05
it to any other channel um i'll take it down just kidding you can also use this video
9:12
as well cool so that's it that's about the content a long talk
9:17
so let's get started with our first content uh that we'll be learning that is user detail service so
9:24
we are all set right now to take control and create our custom user data service
9:32
let's get started and i'll see you in the end of the video
9:43
you can start recording yes okay so let's understand some simple
EP - 14 : UserDetailsService
9:49
thing today so yesterday we have done a lot of uh you know configuration with uh
9:54
jdbc user details manager and today is the time to show you something else and to create
10:00
our own implementation for the user digital service so right now before we get started let me run this
10:07
application on my server and then i'll be showing you something
10:13
like how we'll be creating our own security flow here
10:18
okay we don't want to tie it off with uh spring security stuffs maybe spring
10:23
security give gives us all the rights to create our own authentication i mean
10:29
own way of authenticating the user we can we can also define those things here but before we get started okay my
10:35
application is right now uh started okay this last url is not
10:41
authorized or something why is not asking me to login so i have to
10:46
type here i think my custom login then only i'll be able to come to this
10:52
page looks like this url is not authenticated slash url let me authenticate this url also so the
10:59
by the time someone is going to hit slash he needs to be authenticated first maybe
11:05
i can go to my configuration file and here we go my security config
11:12
if i'll go here so slash is already authenticated or not quarter is authenticated trainer is
11:20
authenticated maybe i can just uh create one more let's say dot
11:29
and matches okay and i will just create one more first
11:36
class and i'll say heads any authority quarter uh coma
11:44
trainer okay so everyone is having quarter and trainer authority
11:50
can access this and also he has to be he has to authenticate right or if you want if you want to make
11:57
this page available for everyone uh even though he doesn't have a coder or trainer
12:03
role maybe i can simply say authenticated here dot authenticated now it's gonna be
12:10
anyone can give the username and password and once you're authenticated he can basically access this last url
12:18
let me do control s and let me wait till my server deploy the changes and then i can hit that slash url again
12:25
is it permitted all or authenticated sir no permit all means
12:31
everyone will be able to access that url even though they i mean there there will
12:36
be no authentication required if you are going to do dot permit all it will not ask you to do log in okay
12:43
but if you're going to say dot authenticated then you have to give your username and password
12:49
and there then you know you'll be able to i mean once you're authenticated you will be able to access that particular
12:54
page okay but if you have to say like hedge authority has any authority coder trainer that means
13:02
you you are authenticated that's fine then you should be have the role either
13:07
coder or trainer then only you'll be able to access that slash url okay so right now
13:16
i hope that if i'll go here if i'll do a slash right now there you go it's navigate me to slash
13:23
my custom login and now right now you know it is asking me to
13:30
go with username and password i remember there is a user what is that user audi
13:36
right rv and rv123 can i do the login let me try obi is the username and or v123
13:45
is the password and there you go right i'm logged in i can go to home and i
13:52
i am logged in right now okay cool so right now i can just do a log out
13:58
and basically before we proceed i just want to you know draw something as of now you have
Understanding the default architecture of UserDetailsService
14:04
learned a lot of things let's summarize those things maybe i want to open my i just want to
14:10
create one more slide so as of now i told about users and user details you know about
14:16
these things and you know about user digital service where we have load users by username
14:22
method user details manager which gives us you know the crowd feature and in memory user
14:29
details manager is basically a class which implements the user details manager and just like that we have jdbc
14:35
user details manager which implements this guy user tools manager and you know that user detail
14:41
service got only one method called load users by username this one is very important because i'm
14:47
gonna talk about these things today okay so before we go for all these things right now let me create one more
14:53
slide let me control c and control v it let me bring it to here and today i just want
15:00
to talk about okay as of now we spoke about user detail service
15:06
okay user details service this guy we spoke about
15:11
and we also spoke about password encoder you know that whenever we are whenever a user is login
15:20
or whenever a user is trying to login imagine and this is the login page
15:27
and if he is giving a v and ob123 that means he is trying to log in here
15:34
now when he's trying to log in bring security framework internally authenticating this particular user
15:41
right now the question is how the spring security architecture is looks like
15:47
i'm not going to talk about the complete architecture right now but i'm going to talk about simple
15:53
things some few simple steps right now and we will complete this architecture later right so now two
16:00
things that we have used so far one is called user data service and one we have used pretty much that's called
16:07
password encoder okay so basically whenever we are authenticating an user
16:13
these are the two things we are using one is called user data service and one is called
16:20
password encoder and why i'm saying whenever we are trying to authenticating
16:25
because if you remember whenever you are doing a login here internally it calls the
16:31
load users by username method okay load users by username method is
16:36
present inside which interface you remember control safety anybody remember load users by using
16:42
service user detail service perfect so user details and we should have user
16:51
digital service which is this one so here we only got one method called
16:56
load users by username so basically you know we have jdbc user
17:01
details manager in memory user details manager if i'll do ctrl
17:06
t you can see we have in memory user details manager and jdbc user details manager who are
17:12
basically you know implementing this interface and overriding this particular method and giving it the implementation
17:19
and based on the user i mean based on us whatever we are using whether we are using a
17:25
in-memory authentication or a jdbc authentication the respective load users by username method is getting called
17:31
right now the thing is that i mean this guy is doing what load users by username it is simply
17:38
doing what anyone we have seen that yesterday any any answer load users by username yeah loading
17:45
username from the db yes loading the username from the db why it is loading the username for the deep
17:51
from the db because it needs to authenticate the user whenever we are trying to
17:56
authenticate whenever we are trying to do a login it say is searching in the db that okay do we have
18:02
this of the user inside the db okay if yes that user is having a valid
18:08
password or not if yes then only he will be able to log in so basically
18:13
is looking inside the db by using what that method that you guys have told user detail service
18:20
and password also it is checking that whether the password is valid or not the way it is searching for the password
18:27
and you know looking for the password by using the password encoder okay so now one question is that while
18:33
authentication is happening these two guys are coming into picture now who is calling these two guys okay
18:40
who is basically calling these two guys there is a guy that guy name is authentication
18:47
provider i can show you here if i go here control safety you can go
18:54
for authentication provider okay the one coming from work dot spring
19:00
framework security dot authentication this is the guy who is basically
19:06
i can copy this one i can paste it on my architecture okay i'll show you i'll just prove it
19:12
how it is calling but this is the guy who is internally calling or who is internally using these two
19:19
guys user detail service and password encoder to re to
19:24
authenticate the user because the user data service is actually you know loading the user from the database so
19:30
actual i mean if you if you see that in actual who where we have the logic um where we are
19:36
basically looking for the user that that code that we are writing here inside the user digital service inside
19:42
that load you just load users by username method if i'll go to that maybe if i will go to user detail
19:49
service if i'll go to one of the implementation control control t jdbc user details manager
19:56
click here control o load users by username here only we got the logic right or
20:02
maybe you know if the user is using in memory in memory
20:08
user details manager here also in this class also we got it load users by username method
20:14
right now this here we got the you know you know logic kind of thing where we
20:20
are basically seeing whether that user is basically present inside the map in in case of the you
20:25
in memory user digital's manager uh it is looking inside this users this users is a map
20:31
we are storing our users here within within a map we are looking inside that whether the user is present here or not and in case
20:38
of jdbc user device manager we know that we are looking inside the database so
20:43
basically this guy authentication provider is using user details service and password
20:51
encoder user data service because internally it got that load users by username method and password encoder together to
20:58
authenticate okay this is the flow okay this is i mean there is some other thing is also
21:04
happening we will complete those thing like you know something some request is coming some
21:10
someone is basically calling this authentication provider and telling him that hey check whether
21:16
the i mean check check that whether it is a valid user or not now this authentication provider is
21:22
doing what it is checking how it is checking by using these guys okay that whether whether it's a valid
21:27
user or not right so the actual authentication is happening here if you are using spring security but
21:33
spring security is saying hey if you don't want to use this throw it away write your own implementation
21:39
but right now we are going with spring security only so let's go with this one okay so now the question is that and one
21:46
more thing i'm gonna tell a little bit of more idea if i'll go to my code okay if i will go
21:54
to if i'll close all these classes no need to get confused i'll close all the classes here
22:03
i'll just simply go to authentication provider okay did i say authentication
22:09
manager previously i should be saying authentication provider this guy is authentication provider okay
22:15
so authentication provider is basically an interface and this guy internally calling your
22:22
load users by username method okay now it's an interface right so we will talk
22:28
about this interface later what i mean how it is basically you know doing all sort of
22:34
works we'll be learning that in depth but if i'll do ctrl t here on this you can see there are
22:40
there are a few implementation and one implementation you can see here
22:46
if i over if i'll open this dow authentication provider okay because authentication provider is
22:53
basically an interface what is the implementation class the implementation class it has is dow authentication provider
23:02
okay now this is the guy where we have that logic right if i do control o if i'll do
23:09
retrieve user okay inside this class we got a method called retrieve user
23:14
and this retrieve user is internally calling i just want to show you one line of code
23:19
don't see here and there just see this line okay i am sure you will be able to understand
23:24
this line okay simple english only read it okay it is saying from the
23:30
current user detail service what is the user data service that the developer is using
23:35
whether it is in memory whether it is jdbc user digital service whether he has written his own user
23:41
detail service because how come this authentication provider will know that which is the user detail service
23:48
that user is using or developer is using okay maybe he might have used
23:53
in memory he might have used you know what we said that uh jdbc jdbc
23:58
user deadlines manager maybe he has his own implementation user digital service
24:04
okay so whatever the user digital service is using call the load user by username method
24:11
and load the user so you can see this retrieve user method is there inside which class go there now
24:19
authentication provider who is this dow authentication provider this is basically the implementation
24:24
class i can just post it here so when i say
24:30
authentication provider right now behind the scene this is the interface and this guy is
24:36
the class okay so now in behind the scene this guy tao authentication provider
24:43
only you know retrieving the user from the database but how it is retrieving
24:49
it is calling the load users by username method from what from the user detail service
24:55
okay now whatever the user detail service we have used maybe you know jdbc in memory or our own user
25:01
service there we have the logic to authenticate the user okay now my question is okay we understood
25:09
few things like uh in memory uh njdbc with the user details
25:14
manager now let's create our own user data service okay and let's see that whether this
25:19
authentication provider so one thing again i'm repeating authentication provider job is to
25:26
authenticate the user the way it is going to be authenticating the user by using the user detail service
25:32
previously whatever we have used those are the internal classes of spring security now
25:38
we will be writing our own user detail service we will be writing our own load users by
25:43
username method just like they have their own method if i'll go to
25:48
jdbc user details manager
25:53
they have their load users can i do control o load users by username they have their
26:01
implementation okay let's write our own implementation let's write this method by ourselves
26:06
okay so what i will do right now i'll close this class i will not use any of the
Developing Custom UserDetailsService
26:12
implementation classes internal classes let's start creating our own because let's say i'm not happy with
26:20
spring security jdbc user details manager i want to use my own one i want to create my own
26:26
user details manager so let's go ahead and do it and it's pretty simple just create a new class put it in a
26:33
package called com dot selenium express maybe i'll put it inside a package
26:38
called service and this is going to be let's say
26:43
cos this is my user details manager so it's going to be your evening batch user user details manager right
26:50
i'm going to say evening user details manager sorry i'm not going to create a
26:58
user details manager if i'll be creating a user device manager then i have to give the complete
27:03
cloud feature let's say my goal is very simple i want to load the data from the database
27:10
okay i don't want to give any option to create user delete user update user things like that
27:16
i i don't because you remember right we got one interface called user details
27:22
manager okay now if i will be implementing this particular interface
27:27
then i have to override all this particular method i have to give the implementation for create user update user delete user
27:34
but no my requirement is right now very simple go to user details service right now
27:40
inside this i got one option called load user by username so let's only use this guy because this
27:46
is going to do my job because my requirement is pretty simple just to load the user from the database i'm
27:52
going to manually install the data here right now okay whenever we'll be doing creating
27:57
stop deleting stuff at that time we'll see that we at that time we'll be using this interface okay let let me close again everything now i
28:05
will go back again i'll just create one more class class
28:11
so this is gonna be your evening user details service okay
28:18
so maybe i'll say user data service impl because we already got a service that
28:24
service is what that service is this kind user detail service spring framework only created
28:31
this interface for us right so let's say that's why i'm saying impl if you don't want to say impl remove it but
28:37
implement sounds better like okay this is implementation class okay and maybe i'm gonna put it inside com.
28:44
selenium express and inside service package okay now there you go i got a class here
28:53
and this is this is implementing user detail service i got a method here
28:59
called load user by username and we have to write our logic here to load the user from the
29:05
database and to validate it okay first of all this is the service class
29:11
so let me write service here and right now my goal here is to load the username
29:17
load the user by username because you will be getting this username what what will be this username
29:22
this username will be whatever will be giving right here during the time of login so we need to tag that username we need
29:29
to look inside the database with that username that username is present or not
29:35
if the username is present here then that's a valid user if the username does not pres is not
29:41
here then that's not a valid user okay so we need to throw an exception that okay there is no user exist here let's say
29:48
someone is trying to log in with a username called you know mayur that mayuri is not exist here in this
29:54
database so i should throw him an exception that okay that guy is not there in our database okay so right now let's do one work
30:02
first of all we need to uh do a db call okay
30:09
with the this guy with this username do a dv call with this username
30:16
to check check if the user is present inside the
30:23
database simple thing only right so now how we will be doing it obviously we
30:28
need to do a dv call how many ways you can do it i don't know whatever the course you have taken from
30:34
me using normal jdbc you can do it typical using spring jbc you can do that using
30:39
hibernate you can activate using spring data jpa you can achieve it using uh you know spring data jdbc
30:46
you can achieve it there are so many ways i mean whatever you are comfortable with with that only you can do a dv call
30:53
right now i feel that everyone is aware about jdbc let's go with the jdbc
30:59
but later we will be while we'll be creating the project we will be using hibernate and whenever we'll be creating you know
31:07
um whenever i'll be creating the ivory is there in the call or something
31:14
he was on the call but i think he needs to leave now okay all right okay no problem
31:22
we can you can hear the recording i think that's what he said that's fine okay so now what i want uh what i want
31:29
to say that okay we want to retrieve the data from the database so whatever the technology you are comfortable with
31:34
we can use that technology right now let's go with the jdbc as everyone familiar with that
31:39
and you guys still some people are learning hibernate right now so i'll just i just give you guys a break
31:45
so whenever we'll move to the next project we'll be start building then we'll be using spring data or we'll
31:51
be using hibernate to do it okay so now first thing is that let me create a dow layer
31:59
where is that uh interface i have to create and i have to create a dial layer
32:06
com.seleniumexpress.dao or i already got it out oh i already got it out
32:12
so in this tab only i can create right right click new and i'll just create
32:19
another interface okay this is sign of dao though for the sign up only we are also
32:24
saving the data okay this is gonna be um let's say the user dao
32:32
okay not a good name but that's okay user dao and inside this i'm gonna have one
32:39
method okay that method is going to be load user or find user let's say
32:46
find user by username okay someone is going to give you the
32:52
username that's what you will be going to get when the user is going to log in so you need to find that user
33:00
okay and you have to you know give it back you just you just need to give a
33:05
user back okay maybe i can say user customer whatever you want to say just say it
33:11
okay maybe i'll just say um what is that table name table name is
33:17
customers right let's let's do one work okay if the table name is customer let me say customer dio okay
33:26
let me change the interface name rename the type to rename the file to customer dio now here
33:32
let's say find customer by
33:38
bless a fine customer by customer name okay now call him now someone is going to give you the
33:44
name string name and you need to give him back a customer object
33:49
so customer you need to give the user back but customer object we don't have so
33:55
let's go ahead and create one so i will be creating that inside
34:01
the dto do we have the dto here do we have the dto package yeah we got a
34:08
dto right give me that here only so go ahead and create the customer
34:15
there okay now we got a customer class and i hope so there will not be any
34:21
you know problem here okay so now this customer is going to have some value and this
34:28
customer i mean whatever the data that we'll be getting from our database inside this customer class only will be
34:34
having those attributes okay or or having those properties so here in the table we have id username
34:41
address name email password roles and enabled let's do one thing copy all the fields name come here
34:47
create a pojo ctrl v uh maybe i'll just minimize this
34:52
one i'll just drag this one to down and let me start creating this clojo private int id
35:00
then the next one is going to be private string username
35:08
then private string address
35:14
then private string name
35:19
then one more private string email
35:25
then one more private string password
35:33
one more the role is basically should be a collection but right now we are only having one
35:39
role right so only one role we are having for one user so let me go with
35:44
private string roles and the enabled is going to be integer or boolean this is going to be
35:51
an integer 0 or 1 let's say private int enabled
35:57
semicolon and semicolon okay i have taken the taken the name exactly
36:03
same as my table in column so that i can use a bean property row mapper i don't need to create any custom row
36:10
mapper if you are using hibernate just define entity here and table here and start
36:15
mapping this particular columns with your table name now i will not be using hibernate but if you are compatible with hibernate
36:22
go with hibernate only so right now what i will be doing i'll be creating
36:27
the gators and setters so i will go to source generate gators
36:33
and setters select everything generate and there you go
36:38
i got the getter sensator for the table now that's it i got the customer object
36:46
close it now this is also fine it is going to give us a customer object back
36:51
so now i can go to my service class the one that i was creating and here we need to do a dv call so what
36:57
i can do basically i can create the customer
37:03
dao customer dio i can create a reference here custom
37:09
radio i'm gonna make it private i'm gonna make it auto where and
37:15
basically i'm gonna do a tv call i'm gonna do
37:20
customer dot find customer by customer
37:27
name and here only i'm gonna provide the user name so whatever the username
37:32
i'm getting that username only i'm gonna pass if it is going if someone lets the moyu is trying to log in this
37:38
will be moyu this will be moyu right now we will be finding the data using using this particular method but
37:45
hold on we don't have any implementation for this customer do right now isn't it if i'll go to the customer dao this is
37:52
the this is just the dao class now let's give an implementation to this particular method
37:57
so that in actual we can get a customer right now as i said you can give the implementation
38:03
whatever technology you want to use use that technology um you know i'm going to use jdbc right
38:09
now so first of all let me create a dao i am here
38:15
class let's say customer to impl okay
38:22
and let's say if i will go to here to the interface section this will
38:29
be my customer dao finish it so i have to override this particular
38:35
method called find customer by customer name so basically here only i have to
38:41
do the dv call and have to lower the user so you can see that customer doi mpl implements your customer dao the one
38:48
that you have created right now so basically the plan is inside the evening user digital service impl
38:55
okay inside instead of saying evening right now let me change it to customer it's gonna sound better customer
39:03
can i hover here rename the file there you go so now customer user data
39:08
service impl basically right now implementing user detail service here we got the lower users by username method
39:15
that's what we have to override because this guy have this method right now here inside this it is
39:21
basically calling the find customer by customer name if i'll go to the implementation this is
39:27
this is where i have to do a dv call this is my own class and here i need to do a db call to find
39:32
the customer from the database okay so right now let's get it first of
39:37
all we need to have the jdbc template object so jdbc template jdbc template
39:44
because i want to call uh template okay and
39:51
let's make it private let's make it automate i remember i have already created the
39:57
jdbc template object in my previous tutorials all right in the configuration file so
40:02
we that will be just you know injected with this jdbc template and here we can just do a query
40:08
jdbc template dot what we will be doing we'll be doing a query or we can also do what is that
40:14
load user what is that sorry how to find a particular object
40:19
i just want to have a query
40:26
is going to return you multiple data multiple rows right now i need to look for query for object
40:33
and let's use this one which is going to take the sql then the
40:40
you know roma sorry resql then the arguments then the row mapper now uh the sql i have to write so what
40:48
is going to be the sql anyone i want to load the user
40:54
so what what i need to do can i do a select start from
40:59
no but we need a specific specific data okay so what what you want me to
41:05
write here i want to load the user anything you can write yeah yeah you can write okay yes maybe
41:13
i'll just write here we'll just see that how what we will be doing later now let me paste all the data so
41:19
that we can use it later let's select maybe i can use here so that there will not be any typo
41:26
select start from customers this is gonna be my query
41:31
let's say use for db now dave db is going to my schema let's
41:36
run this just making sure that i'm getting the data copy this query go back to your code
41:45
now this is going to be your query just wrap this up with a double quote
41:52
and just do a string sql okay now this is the query that i want
41:57
to run pass in this right here the first parameter select customer
42:03
where then you have to find the exact customer isn't it this is this query is going to return
42:08
you all the customers right now if you will be doing a query for object uh with
42:14
with this this one then you know obviously it will not work the query for object will always return you one
42:19
particular you know object back from your database okay so basically now the intention
42:24
is someone is going to give me the username i need to find the details of that particular
42:30
user so i need to use a where clause so maybe i can go there again again and i can do where username
42:38
is equal to let's say let me try with obvi because did that data only we have just
42:44
want to make sure that my query is perfect now it is this is working
42:49
now let me copy this one this is gonna be my query now let me paste it just right here and
42:56
uh this ob i don't want to hardcode it let me use a question mark and now
43:03
this name is going to be replaced by this question mark let's say someone is trying to log in
43:08
with uh karthik here right then in this query if i'll go to
43:14
my service impl customer user digital service impl right here this one will be karthik this
43:21
one will be karthik so here the implementation here only we are doing a call this will be karthik
43:27
this question mark will be replaced with karthik and we will make sure that we will fire this sequel just right here
43:33
the parameter is going to be this name copy this and paste it here and then we need to write a row mapper
43:39
because this is going to get me all the data all the rows in one particular row it is going to get me
43:44
and i need to map it and i will not be writing a custom row mapper right now i can use any any inbuilt row mapper is
43:52
there which is going to help you to map the row with this uh user property bin property row method new user
44:00
sorry new bin property property sorry
44:08
property row mapper where is that uh bin property row mapper this one we
44:15
can take now this is going to be we are going to map the records to the user class sorry what
44:22
which class customer class customer is our uh dto isn't it
44:30
customer right yes we will be mapping everything to here right so id will be bind to here
44:37
username will be bind to here once the this data will be pasted from the database everything will be bind to
44:43
these variables right now let me go to now import and here i should say let me first
44:51
okay now let me say this one will be customer because that's gonna be the type and here i'm gonna specify the type
44:57
customer.class that's it i don't have to write anything this row mapper is going to do all the
45:03
matching let me do ctrl s now why why i'm getting problem here change query to
45:09
query for a list why query for object will not work uh bin property raw mapper looks good
45:18
quality for object why it's not working string object array raw mapper in this
45:24
type of the jdvision template not as not not applicable for argument string
45:30
string bin property raw mapper okay but this should take this parameter is
45:36
going to be sorry for okay can i do
45:43
[Music] okay what what this should have worked it is not taking barack's
45:51
okay let me push it to another okay we'll push it to an object array but it should have take also i think okay no
45:58
problem we'll just push it to an object array i'll just say object array is equal to
46:05
so let's say object array arguments is equal to then my arguments
46:11
are going to be this name copy this paste it here and this arguments right
46:18
now i'm gonna pass it here now happy control s okay man okay i don't know but you
46:26
should have take this that's okay that's okay so now this is fine right now this is gonna get us what
46:33
this is gonna get us a customer object back query for object this is gonna give us a
46:40
customer customer object back now this customer object we
46:46
can return because we are fetching from the database now we are returning it now that's it that's our method
46:52
it's ready right now right this yes
46:57
line number yes line number eight this is gonna be i just want string to create the object
47:03
because we want to auto where this so this is gonna be a repository thank you delib now i can close this one
47:10
i can close this class as well i can close this dow as well now let's go to the main class
47:16
customer user data service impl and here we want to implement the user detail service
47:23
now is it needs to load user by username so that's why i'm doing a db call here i
47:30
am doing customer dao find customer by customer name that is gonna give us the
47:35
customer object right now i can say assign variables to i'm to create a local
47:42
variable i can say customer customer and right here right now first of all i
47:49
will just check if okay if the customer
47:55
is is equal to equal to null okay if i mean if the customer is null
48:03
then we'll just throw an exception we'll just do um throw let's say throw
48:10
user users not found or user not found user not found exception what is that
48:16
exception name user not found username not for me yeah it's on 19
48:21
number line you can take it from that
48:27
not found why it's not coming right here username not found can i do control
48:33
space okay i have not written new keyword man how how i can create an object
48:41
username not found exception and here i can give my you know error message i can say these
48:48
two are not found okay i can say control v and i can say plus
48:55
username not found okay let's let's say that the username
49:02
is only not found that's not there in our database okay or i can say username not
49:08
there in the database just for your you know i mean for your understanding
49:15
so that's okay so now if if it will be null then just throw this exception
49:20
if it is not null then obviously we got we got the customer right okay now we can what we can do we can
49:27
basically return the customer okay but it will not work why it will not work now
49:33
you guys will tell me tell me why line number 31 is giving me problem
49:40
because return type is user details yes return type is user details why we
49:45
need a user details in spring security yes one line answer
49:51
tell it to create user yeah to create a represent user to store users
49:57
okay now the customer class if i'll go to the user details i told you that that
50:02
is an interface so anybody remember any implementation so i told you right user details has all this method
50:09
get authorities get password get user name all these things internally spring is going to use all
50:15
this method to get your password get your username things like that right now basically spring is wanting a
50:22
user details object so that you know it can access the details of our user
50:28
right now what we are giving we are giving a customer okay customer type is not this
50:33
customer is not a user details type right it is not implementing user details
50:38
interface all right so now do you guys remember if i go to the user yes it's user
50:46
user is basically the if i'll do ctrl t user is basically a implementation
50:53
class and right now user basically implements user details so we can use this user class right now
51:00
to create a user object or to convert our customer object to user object now this user object right now having all
51:07
these methods password username authorities and how to create the user object we can use this
51:13
constructor right we can pass on username password and authorities okay this
51:19
authorities is going to be a collection and it's going to be a type of granted authorities and this constructor is
51:25
internally going to call another constructor and it is going to pass in this username password authorities
51:30
and internally all the other things will be set to true all these other values so if i click on
51:36
here now internally there is another constructor it is calling and it is setting all these values
51:42
whatever we are providing and the rest of the value it is making true true to this these things right so main
51:48
important thing is these three things password username and authorities then this is the
51:53
constructor we can use right here in our class so i can close it i can close this user details right now
52:00
this is our own class customer object we cannot return because it's not implementing the user details
52:06
now i can just do what i can create a user object so new user i'll make sure that i'll
52:13
i'll be using the one from spring security is this the one from spring security
52:19
let's see looks like core user details user yeah this is the constructor we can use
52:25
which text three parameter username password and authority click here now obviously the username
52:33
i can get from here so my username will be customer dot get
52:40
name okay the password will be customer dot
52:47
get password and the authorities okay now authorities will be what can i
52:53
do customer dot get roles okay can i do that why it is giving me
52:59
error because if i'll go to this get rolls what it will be giving
53:04
get rolls will give me what see here it will give me a string okay but if i'll go back to my class
53:13
the user if i go to this user constructor uh what is that where is that user
53:18
constructor the one that i'm using this one see the last username is going to be a
53:24
string it is expecting password it is expecting a string but the authorities it is not expecting a
53:29
string it is expecting a collection collection of what type granted authority type okay
53:35
so i have to create a collection then i can put it right there so basically what i will be doing
53:41
i will not pass this customer dot get rolls just like this i cannot because i need to convert this one i
53:47
need to put this particular rules inside a collection then only i can put this collection right here then
53:52
only it will accept it so i'll do what i'll just create some authorities this right here
53:58
i can give some spaces and right here i can say rlist is need a collection object right
54:05
or a list of granted authority so granted authority type only it is going to take right and i'll say
54:12
authorities authorities is equal to new
54:20
rl what about that build method method we can also use the build method
54:28
and we can also that's also fine we can create we can use the build method we can give the
54:33
username customer password and that will be easy isn't it yeah that will be easy
54:38
we can also do that maybe after this we'll do that let's do the complicated stuff otherwise you can just do users dot with
54:44
username give the username as customer.getname with password give this password then then dot roll
54:52
with with roles give the give this particular role customer dot get role and do dot build
54:58
it will give you the user details object return that right here that's the easiest approach but this one
55:03
be comfortable with this approach also because sometimes we need this kind of way the last argument is going to be a
55:10
collection that a collection of granted authority okay so now let me do that maybe next
55:16
time i'll try that one yes maybe after some time we can try authorities dot let's say add
55:22
can i do authorities.rt what kind of type it is taking granted authority right so i cannot do
55:29
customer dot get role here if i'll be giving simple core java it will give me error
55:36
why it will be giving me error because it is it needs granted authority type object so can i do granted authority authority
55:43
called a new granted authority no i cannot do because this one is basically an interface right if i'll
55:50
hover over here this one is basically an interface so do we have an implementation class control
55:55
t yes we have one called simple granted authority okay so it got a constructor where we
56:02
can pass the role and that is going to work so let me let me show you that
56:07
now i can do what i can do um simple granted authority which is going
56:13
to be the implementation class of granted authority and let's say roll number one is equal
56:19
to new simple granted authority you can see it has a constructor so now you can cut this and paste it
56:25
just right here and there you go now you have successfully converted your string role to granted authority
56:33
type because this simple granted authority is the implementation of granted authority now i can copy this role 1 and i can
56:40
simply add it right now it is going to accept it because this add method is right now going to look for
56:46
the object which is a type of granted authority okay so now this authorities i can just put
56:52
it in the third parameter okay because it's going to be a collection okay so there you go
56:58
now we are returning a user object okay so that's fine let me do control s
57:04
after sometimes we'll be trying your approach your approach will be the simplest one the one you set but also this thing
57:12
keep printed in your mind you will be needing this kind of code a lot of time okay as we go progress
57:18
so i think we are done we are completed creating our load users by username method
57:24
now let's see whether the call is coming to our load users by username method or not so first thing we can do anything else
57:32
we are missing everything is fine maybe we can go to our configure method right now
57:40
where is the configure method config method security config here
57:48
no need to use all this database authentication right now simply comment it if i comment it there is no problem
57:55
right i mean you are not getting confused right now my code is not clean you are if you are getting confused i'll
58:01
remove it it's okay if i'll keep this here keep it here yeah okay okay so let me do
58:09
auth dot what is that uh add what is that there is a method
58:15
even if if we don't register also it will automatically catch it because we have given our own
58:20
implementation but here also we got a method that's called user detail service now we can give our user detail service
58:28
object just right here what is that user trail service we have created customer user detail
58:36
service impo let's say um customer
58:42
user details are let's say user details service
58:50
impl okay and let me just start over at it
58:55
and let me basically copy this one and pass it just right here okay i think
59:01
that's gonna be it i don't need i don't think i don't i do need anything if i want i can give the password
59:07
encoder maybe password encoder and obviously whatever the password encoder we are using that
59:13
password encoder will attach to this let's see whether it is working or not let's do ctrl s okay first of all let's
59:20
start it okay let's first run it if any error comes then we will just debug it i think everything else is fine
59:27
now let me just do one thing now it's reloading everything now let me try to login with opie
59:34
and this is the guy which is present in our database now what is the password obvious123
59:40
so let me go ahead and write ob123 login method not allowed
59:47
this is a login issue post not supported
59:52
why why why post not supported
59:58
call stack is this just because
1:00:04
process login is it's a login issue okay post not supported why is saying post not supported
1:00:11
405 i think i'm handling everything correctly can i go to here
1:00:18
enter it and uh let me try using ob in rb123 same error
1:00:27
no i'm logged in i'm logged in this time can i go to home and there you go i will be last running
1:00:34
right why it is saying obviously because
1:00:39
the name i am using so it is printing my okay it's printing my name right so but
1:00:45
i have i have logged in with uh username so what i'm printing there we need to see but i'm logged in here
1:00:51
so maybe i can go to my jsp page login user is of the last panicked he is saying so i just i just logged in
1:00:58
as uh obviously in it we'll see that a village panicle is not okay obviously is the
1:01:04
name so have i given name there there there we go i've given get name
1:01:10
okay so i should say let's say get user name because
1:01:16
in the user name only i am storing uh you know username is only obvi and let's say
1:01:22
let's say this with this one only i i just want to build it so now let me do what just give me a
1:01:29
moment so the query that i have created okay this is fine we'll just uh we'll just see that later
1:01:35
now let me change this name to username let's see whether things are working right now or not then we'll debug and
1:01:40
we'll just try to understand everything now is already done if i can do a logout
1:01:47
can i write here again a b or v123 login logged in can i go to
1:01:55
home page and there you go it's saying hi avi and you can say you can see that logged
1:02:01
in user is obvi okay which got the admin role so now what is happening behind the scene is our own
1:02:08
implementation our own method is getting called okay let's try with the invalid scenario
1:02:14
let's do a log out let me try with something just like this login now is saying invalid login or
1:02:20
password so this is also working fine let's say when the user is not present
1:02:25
inside the user detail service we have already written the logic we are saying if the user is not there
1:02:32
if the user is null throw this exception so now what we can do just for our you know satisfaction we
1:02:39
can put a breakpoint here in line number 28 okay so now we can just do a little bit
1:02:45
of debugging and we'll see what is happening behind the scene and then in the next session we will just see
1:02:52
we'll just go one more step ahead and we will see how the things are working maybe
1:02:57
with a broader view okay so till now we are on the same page or i mean any complexity complicated thing
1:03:05
i don't think i'm doing if you guys understood everything if you guys if you guys practiced everything then this should be
1:03:11
a very easy thing to understand okay now i have already given a breakpoint here in my own class
1:03:17
let me close this thing let me close the customer.java let me close this class as well
1:03:22
now let me try with abhi obi 123 login now the flow came to some here do
1:03:30
a switch okay so do we have any breakpoints earlier yeah we don't have right uh okay we have only
1:03:38
two breakpoints one is in the customer user details implied number 28 and hello
1:03:43
world controller maybe yesterday i have given a inside the delete user i have given a breakpoint maybe i can remove this
1:03:50
breakpoint now you guys can see now the flow came here now we are inside where we are inside
1:03:58
where we're inside customer user data service impl
1:04:03
now here it called our load users load users by username method while
1:04:10
logging in i told that this particular user will be looked inside our database okay so for that right now we have
1:04:17
written our own set of implementation just like user data sorry jdbc user details
1:04:23
manager has done one implementation in memory user details manager has done one implementation obviously is failed
1:04:29
right now timed out but just like that we got one more called load user by
1:04:36
using it okay now if i do you know and one more thing guys who basically call this load user by
1:04:42
username see here dow authentication provider who is that dow authentication provider
1:04:48
see this one this guy i told you here only we have written our logic how
1:04:54
that authentication will happen but who will call this guy this guy authentication provider
1:05:00
but authentication provider is an interface right who is the implementation dav authentication provider so inside
1:05:06
the dow authentication only the dow authentication only basically it
1:05:12
is calling the user detail service load user by username method so now if i'll go back to my code if
1:05:19
i'll click here now you can see if you click here now authentication provider that retrieve user i told you right retrieve
1:05:25
user i have just shown you right if i click here see that method only retrieve this line only i have shown you
1:05:32
right this dot get user data service right now is calling our own user data service
1:05:38
because that's the one that we we have said our spring to look for and it is calling the load users by
1:05:44
username method so here only the call is going okay now this is only getting a user
1:05:49
details object back because also because we are we are only giving a load
1:05:55
when someone is calling load user by user name we are giving them a user details object back isn't it
1:06:01
so right now if i will go back if i will go back to load user by username
1:06:06
so here only now if i do step over it will do a dow call and uh let's see
1:06:13
it will take some time it will do a dow call the flow is gone now once the dial call is over we'll get
1:06:18
our customer object i think it's already timed out we'll see okay now anyhow we got it
1:06:24
now the customer object is this one obvi india enabled whatever now this customer
1:06:30
object is not null so if i'll go next this if clause will be skipped because
1:06:35
the customer object is not null now the collection will be created we are creating a simple granted authority
1:06:41
object once we are creating the granted authority object with our role then we are basically doing what we are
1:06:48
adding the role and we are creating the user now i'll just do step over you will see that again where
1:06:56
it went see where it got the next flow went to where now authentication provider the provider
1:07:02
is what the i told you right authentication provider internally using this retrieve user method to retrieve your user
1:07:08
that's why only the flow is going to load users by username method so right now we'll come back to that
1:07:14
later but you can see this load users i mean this particular if i'll do step over now whatever you
1:07:21
have returned now spring security will be converting this particular thing to something and we will be learning about that later
1:07:28
but right now spring security got the user which is loaded from the database and
1:07:33
you can see it protected the password it has done so many things you know we have only given the username
1:07:39
we have only given the password right now the password it got protected we have also given uh the granted
1:07:46
authority granted authority admin we have converted and given the rest of the things spring internally convert i mean set it to true true true
1:07:53
whatever needed then internally it is going to take this object and it is going to use the way it wants
1:07:59
right now the framework will take control and it will just process this load user object
1:08:05
and just do the valid you know whatever the things needs to be done because the valid user now the i mean that user will be
1:08:12
authenticated now let me do a resume obviously if i do resume nothing will happen here i can do a login again
1:08:19
obviously the login is already done so okay that that time maybe it was timed out that's why only we are having this
1:08:25
issue so now i can stop it and i can stop start my server again but this is i mean the code wise is it
1:08:32
okay or it's not okay and one more thing before i wrap up 746 already i can do just one thing
1:08:38
quickly if you you guys want to try can we go to that what is our class that we
1:08:45
have created um customer user details service impl
1:08:52
go over there try the approach that you suggested maybe you can also create a user by
1:08:58
using that way you can comment this line you can comment this line you can also comment
1:09:06
this line you can use that user's method what is that
1:09:11
users sorry user uh coming from work.spring framework
1:09:16
ordered user details then dot with username
1:09:21
username is going to be from this customer you got your username so i can just paste it you can do customer dot
1:09:29
get user name then the password maybe you can do dot
1:09:35
password the password is going to be what customer dot get password
1:09:42
and the next one is going to be roles and i don't think we have to do all this drama here
1:09:48
and we just can pass the string role and the role is going to be what customer
1:09:54
dot get roll okay customer that get rules okay that's our method
1:09:59
maybe after that we can simply do build can i break this line with username password
1:10:09
rules and i'll do last at last i'll do build okay can i do build here is my
1:10:16
crossover main dot build now this is going to give me a user details object control 1
1:10:22
assign the statement to the local variable it will give me the user object right let's say it will give me a user
1:10:29
object or customer object whatever you want to say let me say let me for now let me say user details
1:10:36
because this will make more sense right now this user details we can right now return here
1:10:43
remove it return it now this will be more simple okay even though we if you don't want to
1:10:50
we we also can create a class like user and we'll be doing in the next class but for
1:10:55
now let me do ctrl s this should also work and here this will be more easy for you
1:11:02
guys so maybe i can start the server test it once
1:11:07
and then i can wrap up okay so it started i will go
1:11:15
here can i go to home right now no it's long so
1:11:22
basically can i go to slash i can try it's asking me for log out login but
1:11:29
home page is also not secured maybe we can also add the security stop there
1:11:34
and right now i can do username is avi password is going to be a v123
1:11:42
login and there you go i'm logged in so that is also working i can go to the home page now i'm there
1:11:49
if i do log out let's say if someone is locked out and he is trying to access this home
1:11:55
face oh there you go he is able to access but the principal dot get name is causing the null pointer exception but
1:12:00
why we should give the access to this can i secure it copy this one go to your
1:12:07
which one that which one which page is that uh config class sorry config method
1:12:15
and here we got this method configure maybe i just want to add one more
1:12:23
and control v home also i want to authenticate it right and home can be and it can be accessed
1:12:29
by anyone who is authenticated okay so i just added one more pattern to this
1:12:35
now let's go there and let's try to hit this home again and there you go you cannot access it you need to log in
1:12:41
avi i'll be one two three log in and i'm
1:12:46
logged into this particular guy log locked out guys
1:12:52
are you guys comfortable with this you guys okay if you understood everything that i have taught previously
1:12:58
then you should be okay this architecture stuff will be completing step by step
1:13:04
maybe within a day or two i'll be completing next week i was planning for another module but we can continue this work or do this
1:13:11
thing for next two to three days so that some people are also learning some other stuff so by that time they
1:13:17
will be priests and by that time will be also complete our spring security architecture so this is gonna be your level one in
1:13:23
the level two i'll be teaching some more stuff in your spring boot course whoever will go to the micro services
1:13:29
one i'll just give you a level three and after that you know if you have something else
1:13:34
then you need to send me to a different trainer so that he can teach me something new then i can teach you in there in a level
1:13:40
four course but i don't have that level for right now so whatever i have i'll just distribute
1:13:46
it in three parts and i'll make sure to give you everything even though you are going for micro
1:13:52
services or not i'll be providing you everything otherwise i'll just give you those session whenever i'll take those in
1:13:57
micro services i'll send you those sessions okay no one need to register or think just for spring security
1:14:03
i i will provide you those things for free okay no need to register and yes so right now the first priority
1:14:10
here is guys we need to understand the architecture the second priority is we'll go a little bit internal we'll do some handstand
1:14:16
the third priority is you know we'll go to those oauth jwt stops and we'll bring in microservices and
1:14:23
we'll see everything on action and last step will be start working with angular there will be a lot of rest
1:14:28
calls and at that time we can also play with the security stuff and at that time to understand those top
1:14:33
this basic stuffs are very required and that's why i'm going very slowly guys okay and uh you know make sure that
1:14:40
right now only you are comfortable keep keep practicing because if you'll not be understanding this whenever i will be
1:14:46
saying authentication provider you know authentication manager filters you know you'll be get confused so right
1:14:52
now only you just complete it next we'll take care okay now tell me
1:14:57
how you guys are feeling you guys are okay any questions i'll just take few questions and then i'll just wrap it up
1:15:04
yes sir yes yesterday we learned about jdbc user retail manager
1:15:11
for that we were overwriting or redefining the queries yes okay but internally jdbc user data
1:15:18
manager only having the load users by username method and that is only getting called right now we are creating our own yeah yeah
1:15:24
yes go ahead so so if we are defining our own load user method okay so
1:15:31
now we don't need to override those query or we have to we don't need we don't i have
1:15:37
commented everything right yosh where is that where is my eclipse one sec
1:15:43
uh there you go uh my security config go to the top
1:15:50
nothing is there no this query all the query that i have written yesterday i have overwritten right
1:15:55
this thing we we okay you are talking about we have created about bean in beans those things also not required
1:16:03
this thing we are not at all using where we are using this guy we're not at all using this one we can we can delete it
1:16:10
but let's keep it because maybe in future we'll be having some work but you can also if you have a doubt you
1:16:16
can that's good that you have a doubt you can just comment it josh and then you can try this guy we are not
1:16:23
at all using right now this is this guy is not in the picture right now so maybe
1:16:28
we'll just wait for the server to kick in the changes then i can this is the call stack only
1:16:35
right okay okay why why why okay there is some dependency i think some here
1:16:40
isn't it so in which class yes yes there are some dependencies
1:16:46
let's let's not uh do all this thing maybe you can try yes but this guy is not getting used because in this
1:16:53
class we got a load user by username load user by username okay this load user by username reuse
1:17:00
which query it uses his own query right and i told you everything about
1:17:05
everything about that yesterday and you also know that this query whatever we got this is also
1:17:11
overwritten but whatever our overwritten query also not getting it not getting used so don't worry about it you can just try to
1:17:18
remove all the references of user details manager and just try to you know do a login all right guys so
1:17:25
i just want to give you a little bit of more information maybe we will talk about these things later in the session
1:17:31
but right now while editing i believe that a little bit of more information will help you to understand these things
1:17:36
better the question that eos asked me right now i just want to give a little bit of more
1:17:42
information to that see that here guys i'm inside my my security config file
1:17:47
okay and of course here i have a configure method over here because i have extends uh this particular to this
1:17:54
particular class called web security configure adapter and of course inside this configure
1:17:59
method i am i'm basically defining that where my spring security framework
1:18:05
is going to look the user or where my spring security framework is going to load the user and that's
1:18:12
what previously i have written the code just like this can i do a ctrl shift f to this command shift f okay now this
1:18:19
looks better right so right over here if you see uh what i'm doing over here here to this configure method i'm saying
1:18:27
that hey i am basically going to tell you that you basically go ahead and run this couple
1:18:34
of queries um which is going to be uh going to be selecting the username password enabled
1:18:40
from the customers table okay and basically you are telling here to the framework to load the user
1:18:47
by running this particular query and obviously you are not writing um a different kind of things right here you are not
1:18:54
writing your own load user by username method and basically load user by username method
1:19:00
is getting called by the framework and right here in this case the load user by username method of the jdbc
1:19:06
authentication is going to be get called so right now if you're going to see over here
1:19:11
i'm going to tell you a little more thing just listen to this very carefully here we have something called authentication manager builder
1:19:18
we have something called auth we are telling this we are we are just tagging something to this earth this auth is what
1:19:24
this auth is authentication manager builder so this is a particular class which is going to
1:19:30
help me to build something called authentication manager okay we will learn about this authentication manager
1:19:36
later in the course but for now you just remember this authentication manager is going to help
1:19:41
you or or to go help the framework where basically we have those users defined so that this
1:19:48
guy can load this up okay i mean i'm telling it in very simple what in in very plain one
1:19:53
okay right now to this auth we are saying that auth dot jdbc authentication okay and we are
1:20:00
saying dot data source that means we are saying that hey we're gonna do a jdbc authentication
1:20:06
okay and this jdbc authentication is gonna do what you know that this particular method if you're gonna go over
1:20:11
i mean see the internal of this particular method jdbc authentication internally it is gonna use the jdbc
1:20:19
user details manager if you don't believe me you can click over here okay it will go to this particular uh
1:20:25
constructor and inside this particular constructor it is calling it another uh you know object of jdbc user details
1:20:33
manager configure click over here you will again go to some other method and you can see right here the jdbc user
1:20:39
data manager configure internally calling it another method called jdbc user details manager and this is the class that we have
1:20:46
already discussed if you're gonna click over here look at that this is the class that you have already acquainted with
1:20:52
right this is your jdbc user details manager class and inside this class you have a load
1:20:58
user by username method and this method is getting called to load the user
1:21:03
from the database by running the query it is doing a jbc template dot query and it is running
1:21:09
a query and right now it is not running the default query it is running your query right now let's go back to our
1:21:17
mysecurityconfig.java and here what you are doing you are you are you are saying inside the configure method if i'm gonna
1:21:23
you know expand this inside the configure method you are saying that hey just go ahead and use the jdbc
1:21:29
authentication that means use the load user by username method and run this query to find the user from my
1:21:37
custom schema and here i have stored my users in my custom schema called customers so right now internally your
1:21:44
jdbc user details manager is basically in a running the query
1:21:50
this particular query and finding the data like username password and enabled from the customer table
1:21:56
right so here i am not using my own implementation class i am using the jdbc authentication method
1:22:02
which is internally calling the jdbc user details manager load user by username method right and
1:22:08
that's what you have seen jdbc authentication so you're going to use the load user by username method of jdbc
1:22:14
user details manager you are writing data source here while you're writing data source you are giving the data source object if you're gonna
1:22:19
if you're gonna uh go to your configuration file if i'm gonna do a control shift r and if i'm gonna do um star security
1:22:28
uh sorry mbc config file let's say config okay if you if i go to your app
1:22:35
config file let's say i'm going to this app config file which is my mvc config file here you have defined
1:22:41
the data source and the data source is going to connect to your database the data source the data source is going to connect to this
1:22:48
particular schema called dev dv schema because inside the dev dv schema you have the customer table defined so
1:22:55
here here you are using the data source that's why you are saying data source that hey jdbc user details manager use the load
1:23:02
user by username method and connect to this database called dave db
1:23:07
and run this particular query this particular query will use uh use the customer table and the
1:23:13
customer table is there inside that schema called dave db okay if you if you're gonna
1:23:19
see inside my mysql server if i have open that do i have the mysql server open so i'm
1:23:25
gonna show you something quickly just to give you some better clarity so you see that we have a day of db
1:23:31
day of db is my schema this is my data source is pointing to and inside this i have a table called
1:23:36
customer and inside the customer i have that row that you have just seen all right so there you go so jdbc
1:23:42
authentication this is gonna call the load user by username method of jdvc user tools manager
1:23:48
and the data source it is going to use it's gonna point to the dev db table now i'm gonna run this couple of query
1:23:54
to find out my uh you know a user name and password and enabled column
1:24:00
from the uh from the customer table and here i'm telling that use the password encoder so and so all
1:24:07
right and if you have a password encoder is already defined then also there is no need to do that
1:24:12
by default spring is gonna use that uh that you have defined here maybe if you have defined big crypt it's
1:24:17
gonna use big crypt if you have defined knob it is gonna automatically gonna configure that no password encoder for
1:24:23
you but right now let's say if you don't want to say this that hey don't use this one i don't want to use
1:24:29
this jdbc authentication which is internally going to call the load user by username method of the jdbc
1:24:36
user details manager if i don't want to do that that's why that's when i'm going to tell to this configure method
1:24:42
i'm going to tell it to this guy which is authentication manager builder which is going to help me to create an authentication manager object
1:24:48
what is authentication manager for now you just understand that it is going to help you to look for the
1:24:53
user somewhere that you are storing we will learn about this authentication manager pretty much detail in the future lesson
1:25:00
don't judge me by this particular line but yeah for simple understanding i need to let this authentication manager know
1:25:06
that well man you need to auth this authentication manager builder man
1:25:12
authentication manager do one thing load my user details load my user object or look
1:25:20
inside my user object by using my own custom implementation
1:25:26
which is going to be customer user data service impl so here i'm gonna say uh let's say
1:25:32
load what is that method user detail service okay there you go user detail
1:25:38
service now the user digital service that you have to use is this one okay so load my user by calling
1:25:46
the load user by username method defined inside this particular class the class
1:25:52
that i have just developed look inside that particular class use the load user by using a method of that
1:25:58
particular class and load my users accordingly because i have written the logic right there
1:26:03
and that's why you are writing like this and if you want to write something like this that previous stuff that you are doing
1:26:10
auth dot in memory authentication or auth dot jdbc authentication whatever the methods that you are calling
1:26:16
previously that won't have any value because you are telling right now that hey i have my own implementation and use
1:26:22
this implementation more about this we'll learn later just giving you a heads up in case if you have any kind of
1:26:28
confusion right making sense yours yes sir okay next question please oh no
1:26:36
so silent today my question is uh not related to
1:26:43
whatever you have uh teaches us right now but my question is like uh can
1:26:48
you just open that uh sts
1:26:55
where is that sts yes which class yeah so uh in uh
1:27:03
see that jdbc user details manager dot class file no the extension is dot class
1:27:09
but uh i have seen that dow what is that draw authentication pro
1:27:16
provider it extension was uh java i think that wasn't okay
1:27:23
so yeah but okay let me do control safety now authentication provider this is the
1:27:30
one you are saying people over here uh authentication provider
1:27:36
authentication this is the authentication configure right can i close everything
1:27:43
close others control safety dao authentication provider okay
1:27:50
now this uh so dot class dot java when we have the dot java and when we
1:27:56
have the dot class file when we compile the dot cloud java that will generate us the dot class isn't it
1:28:03
yeah so basically these are all i mean i'm just retrieving from the package only you know this uh this is what this is a
1:28:10
which kind of file a moyu this is a jar file right yeah that file is what
1:28:15
that file is the collection of dot class file isn't it yes yeah so yeah this is all our dot
1:28:22
class file only okay okay i i thought that
1:28:27
was java file brain fed friend fed moyu
1:28:32
sir means uh we cannot change this price no we cannot change in there we cannot
1:28:38
change this code we can discord yes there is a way to change it i'll just tell you you can also unwrap
1:28:44
this particular package and you can also change this particular thing but
1:28:49
that is going to give you a lot of problem i tried doing it sometime but that's gonna give you a lot of
1:28:55
issues and you know but you you can change yes so basically what what we used to do
1:29:01
uh when in our production there is some problem uh with uh i mean where basically the code break
1:29:07
i sometimes get the jar file then there is some some tools by using that you can unwrap
1:29:12
that particular jar and from that you can open the class and you can start you know doing whatever you want
1:29:19
with that particular chart yeah but you know that's this for some other purpose and
1:29:25
yeah why why we need to change their code rather we just create our own class right yeah yeah right yeah extent can you
1:29:32
please tell me that uh what are the talents i'll just bring you that uh tool name okay okay
1:29:41
thank you no problem next question please always got different different doubts isn't it but uh
1:29:48
i'm not sure but we are not supposed to see dot class file right
1:29:53
class dot dot java no we'll take that to next class i want to go
1:29:58
please please ask me your question if you haven't yeah we have a class yes tomorrow morning 7 30 right
1:30:05
but i know one sec one sec just let me check that do do we have any other doubts so that we can stop the
1:30:10
recording uh yes you didn't ask me anything today you are okay i had to leave multiple
1:30:17
times so i could not collect everything that's the reason i don't have question make sure make sure no you should go
1:30:24
with the recording and practice uh in this weekend only right and ping me if you need a ping in
1:30:30
the group only a lot of lovely people they will help you sure that's that i know yeah yeah
1:30:38
no questions or you're okay now whatever yeah whatever yeah the same
1:30:44
questions okay okay okay all right yes yes yes yes uh you can stop the recording
1:30:50
and we'll just discuss about our class all right so hopefully you have completed this episode and you have practiced it as well
Ep - 15 : DAO Bug fix / Code refactor
1:30:57
but there is one issue that i want to fix and i want to address that i have done in the dow layer
1:31:02
so if you are a fresher or if you are a beginner to spring security or spring framework or if you are a
1:31:08
if you are a complete newcomers to spring then i will just recommend you to watch this particular section
1:31:13
but if you are a a experienced developer then please skip to the next section and
1:31:19
the next section is starting from this time stop so use this time stamp and go to the
1:31:24
next section so whenever we're gonna address that issue later maybe you know you can fix
1:31:29
that by your own so it's gonna be it's not going to be that much challenging but i want to show
1:31:34
to the people who are just starting how to debug a particular thing and how to basically
1:31:40
uh i mean i mean think like okay what is the problem and how can we just track an issue like
1:31:46
you know we don't know whenever a issue comes we don't know where is that issue so how will be tracking that issue
1:31:51
that thing i'm addressing right now and the bug is actually in the dow layer so let's go
1:31:57
ahead and fix that
1:32:11
[Music]
1:32:22
i'm recording this video around four months later of the you know of the original series and you
1:32:28
can see that i have tried replicating your spring security evening project again so i have created a new project called
1:32:35
spring uh security evening new by copying out your original project and there are some
1:32:40
more code you'll be seeing right now don't worry we'll cover them later in the series but for
1:32:46
now i want to go to the exact thing that we have developed in the service
1:32:51
we have developed this particular you know we have created this service impul
1:32:58
okay and here is here is some bug and that i want to let you know about okay so this is the code that you have
1:33:05
written and maybe you're gonna try out this particular code today but maybe one uh you know issue you'll
1:33:11
be finding here okay i'm gonna let you know about that particular issue in light number 27 will have the issue
1:33:18
okay so let's try out like you know how to cast this issue what what the particular issue that i'm
1:33:24
talking about maybe you don't know about it and maybe in your real time also you'll get some code where you don't know where
1:33:31
where is the issue how you're gonna track that out okay so first of all this load it was just by
1:33:36
username method here only i know there is some bug so but you don't know what is the line um that's gonna create the bug and what
1:33:43
kind of bug that i'm talking about so what i'm gonna do i'm gonna simply put a breakpoint in in line number 25
1:33:50
and i want to you know debug the things and i'm going to let you know the issue if i want
1:33:55
i can straight away fix the code but i want you to see this particular thing so that you know it will be really good for you whenever
1:34:03
you are you are just getting stuck with this kind of issues right so maybe first of all let me tell you
1:34:09
the issue okay um so can i start my server in
1:34:14
debug mode first of all my debug is getting timed out again and again so i'll go to the timeout i'll increase
1:34:21
the timeout first so let me make the timeout as 130 second
1:34:29
okay that's gonna be pretty much it ctrl s to save it close this one now i'll just start this
1:34:34
particular project in debug mode so run is sorry debuggers and debug on server
1:34:41
okay i'm going to do a next i'm going to do a finish a simple mistake only i have done so
1:34:47
just have a look at that issue okay so it is telling me to switch
1:34:53
so i'm gonna do a switch okay so i'll make sure that there is uh
1:34:58
no breakpoint can i go to the breakpoints and all these breakpoints that i have
1:35:04
i'll just remove it for now okay so i'll just did a right click remove so
1:35:09
all the breakpoints are right now gone so i'll just resume my program so it will start my application perfect so now i'll go to
1:35:18
username and i have told you right in my mysql workbench i got this customers table and maybe you
1:35:24
can see couple of data while i was teaching while i was editing i was i was um you know showing you this particular
1:35:31
record maybe this record we have inserted later in the course that you will be seeing and experiencing later
1:35:37
but let's go with this ov user which password is five ob123456 now let me go back to here
1:35:43
let me start logging in with avi and let's go with his password one two three
1:35:51
four five six and this should be preceded by obvi one two three four five six
1:35:57
let me do a login okay it's locked in okay sorry i have just removed the
1:36:02
breakpoint right not a problem okay i'm able to log in right now simply i'm able to log in
1:36:08
and if i'm gonna go to home okay no problem you can see obvious logged in with the valid password
1:36:13
if i do log out you know it's locked out okay i'll just ask you a question otherwise
1:36:19
okay imagine i'll just give a random username and a random password then what will happen if i do login
1:36:25
where the call should go the call should go to here right to this particular class this particular code that you have
1:36:30
written the call should go to here but now here the problem here is
1:36:36
obviously whenever this line will trigger find the customer by customer name and whenever you are going to pass the
1:36:42
name which i am you know giving this name right here to this at that time this guy what you are
1:36:49
expecting is going to get you a customer if the customer is not present in our database then this is gonna give you now if it is
1:36:56
gonna give you no then obviously this this statement will be executed and it's gonna throw us this exception
1:37:01
so is it actually throwing that exception let's test this out so what i'm gonna do i'm gonna put a breakpoint here in line number 29
1:37:08
i'll go to the login form okay now i'll do it another login okay now it's saying invalid login so
1:37:15
why it is not hitting my uh i have started my server in debug
1:37:21
mode only right so why it is not okay okay because it is not hitting the slide number 29
1:37:28
because this particular e block is never getting executed the code is not coming to here
1:37:35
okay the flow is never coming to here this is the issue i want to point out so you can see right now in our you know
1:37:42
application okay so here we are getting a issue incorrect result size expected one
1:37:50
actual zero i'm going to tell you about this why it is why we are getting this error but the one take away i can show you
1:37:57
right now you can see i i have a debuff debug point in line number 29 so whenever i'm doing a login with an
1:38:04
invalid user let's say i'm here let's say i'm hitting an invalid user whenever i do a login here
1:38:09
i'm sure that this data is not available in my database so if i'll go to the user data service
1:38:15
impl whenever i'm putting a breakpoint in line number 29 i'm sure that whenever this particular
1:38:20
statement will be executed it won't get me any data from the database so this will be now and if it will be now the flow should
1:38:27
come to here but no it is it is not returning you know right here only it is throwing an
1:38:33
exception and the flow is never coming to here in case of a invalid scenario the valid
1:38:39
scenario is working in valid scenario you'll get a customer then obviously these things are getting executed and you are returning a
1:38:44
customer back that's a different thing what about the invalid scenario so i'll show you one more thing put a breakpoint
1:38:50
in line number 25 okay and i'll go to the login i'll do login right now see
1:38:55
now the flow came to here in line number 25 my flow is here in the line number 25 so now this particular method will be
1:39:02
executed find customer by customer name okay now i'm sure that whenever you are
1:39:08
going to do a step over the flow will not come to this line the program will not come to this
1:39:13
line you see whenever i'm gonna do step over you'll see that the exception will be thrown
1:39:20
i'll did a step over now i'm sure it's gonna see now we went to the
1:39:27
some particular method and see it is throwing it if i'm gonna zoom this zoom this particular code don't see whatever the
1:39:33
code they have written right the only seed here it is coming to a cache block and it is throwing an internal authentication
1:39:40
service exception anyhow it is throwing exception only if i'm gonna do step over again so it
1:39:45
will go to next layer list next layer and it will be keep throwing that exception see it will be keep
1:39:50
throwing that exception so if i'll do step over step over step over it will be start throwing you
1:39:55
exception only right so now if i'm going to do resume at last we'll get an exception if we're gonna
1:40:01
see here we'll we'll get a exception incorrect result size expected one actual zero why we are
1:40:07
getting that exception so right now whatever we pound so
1:40:12
in the line number 25 the exception is occurring when the exception is occurring when this find customer by customer name
1:40:19
is getting called if i'll go into this this is the interface i'll go to the implementation now what i'll do
1:40:25
i'll put another breakpoint here so this is the dow class that we have written right and this method that we have used to
1:40:32
retrieve data from the database this method only causing you the exception i'm just giving you a hint previously
1:40:38
but let's say i don't know about this so i'll put a breakpoint here in the line number 19 okay so now i'll go to the login page
1:40:45
so right now let's do a login again the flow will go to here okay so now the flow is where in the
1:40:51
load user by username method of the customer user data service impl now a call will be made to the find
1:40:57
customer by customer name method now if i'm gonna do it step over then obviously i had a breakpoint there right
1:41:04
if i'll go to the implementation i had a breakpoint here in line number 19. so i'm sure if i'm gonna do it resume or if i'm
1:41:11
gonna do a step over or step into it will go into this method find customer by customer name let's do a
1:41:17
step over see i came to my customer.impl this method find customer by username
1:41:24
whatever the method that was using the flow came to here so we got a sql to a staff over
1:41:29
now the sql is ready now we have prepared the args in arcs we have the username the
1:41:35
username we are putting it so username we are getting here right whatever the username we have entered in the website
1:41:40
that username is coming here name so you can see that is the username we are passing okay so again it's timed out
1:41:47
even 120 second is not enough let me do okay not a problem so we are getting uh the
1:41:52
username just right here now we are we are preparing our sql okay so our sql is this one
1:41:59
and then we are preparing our arguments our arguments will be a array which contains our username and then we
1:42:05
are preparing this query jdbc template we are we are making a query by using query for
1:42:11
object method right and here we are passing in our sql our sql is whatever then we are passing
1:42:18
in our arguments our arguments is whatever we are giving here that arguments and then a row mapper to map the data
1:42:25
which is going to be retrieved that particular row i want to map it to a object that object is customer object right and
1:42:32
i'm gonna get back my customers back now the thing is that whenever we are making a call right
1:42:37
this query for object method is gonna return you an exception okay so i'm going to show you
1:42:43
one thing if i'll do a step over obviously the name that i'm passing this name is
1:42:48
not exist in my database for this name we don't have any data in our database so if i'm going to do step over you'll
1:42:54
see that i'll go into the exception this query for object will throw an exception see
1:43:00
it is throwing an exception internal authentication service exception whatever whatever it is throwing exception right okay what
1:43:07
is the exception query for a result basically throw let me tell you that okay and in this scenario you'll
1:43:12
get the exception let me tell you that so first of all let me do resume all right so now let me go to the login
1:43:18
okay now let me do a refresh this particular page let me go to the main page okay and right here let's give
1:43:26
a valid customer a b is the valid one and a valid password obvi one two three four five six enter
1:43:34
okay the flow went to load users by username method we are getting the username right here
1:43:40
then with this username we are making a dv call just right here and now whenever i'll do step over i'll
1:43:46
go into that db method now i'll do step over step over here only we are making the
1:43:51
back end call we are making the dv call just right here by giving in our sql our sql is select
1:43:58
star from customer and this question mark will be replaced by these arguments this arguments whatever we have ob is
1:44:05
the argument right now we are getting this is a valid argument because the name is avi if i'll hover over here the
1:44:10
name that i'll be getting here is avi and then the row mapper and in this case the query for object is working good so
1:44:17
if i do step over now you'll see that if that customer exists in our database the data will be
1:44:22
retrieved here by the customer if i'll be hovering over here i get my customer data right i got my customer
1:44:29
india can i hover over here again india enabled email id and everything that i'm
1:44:35
getting here right so not a problem so i'm getting all these things then i'm returning a customer do a step over again
1:44:42
whichever the method who called this particular method the flow will be go back to that particular method see this
1:44:48
here only this load by username method only called this particular method right so the flow came back to here now if
1:44:54
i'll do a step up or whatever the customer this particular method returns i got that customer here i got the customer back here now
1:45:01
obviously this customer does have a value right so this particular if block will be skipped because this will be false if
1:45:07
i'll do control shift i on this so you can see a customer equal equal to null this is returning you
1:45:13
false if i if it is returning you a false then it will not go into that if flush and obviously right now it is going to
1:45:19
create the user details for you and now the user details object is ready our name is obi password is whatever
1:45:25
enable is true everything is set then now this particular object will be back to whoever the method called the
1:45:31
load you just by username method you know who called the load users by username method it has been called by dow authentication
1:45:38
provider retrieve using method so here only the object will become back and then
1:45:43
the spring security framework will process that however it is gonna process we don't care about it right now
1:45:48
let me close this so this scenario is working so now let me tell you the problem that we are having so now if i'll go
root cause analysis [ query for queryForObject()
1:45:55
back to my main method so this is my main method right main method in the sense the important method called load user by
1:46:02
username all right so here guys understand one thing so here you are doing a db call right
1:46:08
whenever you are doing a dv call we are doing the dv call with query for object this is the jd basic template
1:46:14
method jdbc template api method kodi for object now this method says that well whenever
1:46:20
you gonna call me whenever you are using me make sure there is a valid data present in the database
1:46:27
if the data is not present in the database then i'm gonna return you an exception
1:46:33
okay i'm gonna return you exception data access exception so the problem with query for object is
1:46:39
is always returns an object a one object is gonna return you one object we're writing only right
1:46:45
query for object so we are expecting that whenever we are firing this particular query
1:46:50
only one record will be get retrieved from the database obviously we are only retrieving for the
1:46:56
particular user of elash and if that guy or b with the username is present in the database
1:47:02
only that record will be retrieved and we are storing it with the customer that's fine with the valid scenario if
1:47:07
the data exists in our database but if the data does not exist then the query for object is always expect that
1:47:14
it should return a data it should return something if the query basically getting felt
1:47:19
obviously imagine if some you know some other um you know username which is does not exist in a
1:47:25
database if you are running that query obviously that query will be failing if the kodi will be telling this query for
1:47:31
object is returning you an exception and what is that exception that it is expecting
1:47:38
it is the result size which is expecting is one but in actual it is zero because when
1:47:44
the query is basically filled no records is getting returned to it if there is no record return to this
1:47:50
then obviously the actual is zero but it is expecting one record and that's why only the uh
1:47:55
this particular uh query for object method is returning an error okay the exception now that's where the
1:48:01
problem is coming for us so the query for object is failing whenever we are giving a different data just right here let's
1:48:08
say login let's say some different user which does not exist if i do login can i go to the main url
1:48:16
again um enter okay let's say some random user
1:48:23
some random password login in this case let me do a resume i'll go straight away into that method
1:48:30
that dow method now if i'll do step over step over the name obviously this name does not
1:48:35
exist in our database so this query for object is gonna be failed and if it is gonna be felt
1:48:41
because that this user does not exist in our database so it is expecting at least one record
1:48:46
to get back while this particular you know uh statement rain but actually there is no record got back
1:48:53
and obviously it is throwing me an exception if i do step over i'll go into the exception and that is the problem which is getting
1:48:59
caused by that particular method and that's why your your stupid trainer
1:49:05
does a stupid mistake and that's why you got a issue right now let's fix this
1:49:11
out so now let me go to the main class so let me go to customer now customer mpl that
1:49:17
authentication let me close everything let me go to this method now this is the class and this is the method which is actually
1:49:23
causing us the problem okay the problem is getting caused whenever this particular method is getting called
1:49:29
when a username does not exist in our database so right now let's do one thing let me just
1:49:35
fix the root okay so let me go to the open implementation okay now let's try to fix this code okay
1:49:42
how can we fix this code instead of query for object what i want guys i want to use the simple query
1:49:48
method you know right in your jdbc course query method the query method always you
1:49:53
know returns you a list of object obviously if there is only one record also getting
1:50:00
back by this query it is gonna get you back one record only but that record will be in a list
1:50:05
right i told you that in my jdbc course so not a problem so now this thing will work fine
1:50:11
but now the return type i will just remove now this should work fine let me terminate everything okay now
1:50:18
i'll just fix this out i'll do control one assign statement to a new local variable and it is going to return you a list
1:50:24
so i will say it customer so i'm sure that right now whenever this query will be
1:50:30
run select star from customer when the user name is equal to ob then ob data will be you know only be
1:50:38
pulled there are many data years but only one record will be pulled out because of this query
1:50:44
but that record will be pulled out with a list okay the list will have only one
1:50:50
data inside that okay so the customer data is here now we cannot directly return this customer just right here isn't it so we
1:50:56
have to return the list of customer or we can do a filter here only we can just do
1:51:01
customer dot so this is my list right customer
1:51:08
so dot get and get off index zero okay
1:51:15
because we know right only inside this list customers let me say customers because it's a list so inside this list only one record will
1:51:22
be there so i'm directly paging the get0 method so get0 will have the customer there right
1:51:27
so let's see but we'll have another problem okay we'll have another problem so i'll
1:51:33
just show you that we'll have some fun i'll go to the login method now let's let's first try test out that scenario
1:51:40
okay now i'll just give some data value data ob n ob one two three four five six
1:51:47
which is exist in a database login could not load con is not able to connect to the server let me start my
1:51:53
server in debug mode again okay so my server will be started i'll
1:51:59
show you one more problem and i hope that you guys are excited to see this issue so let me do login okay now the flow
1:52:06
came to load users by username method okay now let me do a step over if i'll do a
1:52:11
step over here now the flow came to our find customer by customer name is our dow method right
1:52:17
now here we have fixed the issue let's see that whether the things are working fine or not so now whenever the
1:52:22
jdbc template query ran what is happening well
1:52:27
we should be getting data we should get a list back so are we getting a list back we should
1:52:34
be getting a list back let's see that okay can i hover over here there we go
1:52:40
our list we are getting with one customer inside and i if i'll you know open this particular list
1:52:46
then i should have a customer data so why i'm not able to see that data
1:52:51
uh object collection collected exception occurred while you are retrieving the value
1:52:57
why is that can i see that here if i'll go to the variables
1:53:02
if i'll go to the customers the request is timed out man if i'll
1:53:08
expand it object collected exception occurred i don't know what it is
1:53:14
okay why it is why it is happening can you can i do stop my server again can i go to my server
1:53:20
again first of all let me just increase the timeout even more can i go to the timeout
1:53:26
and let me increase it to one let's say
1:53:32
let me just increase it to 500 more than 500 control s so 500 second
1:53:39
will be enough i believe now let me try to hit this one again so can i do
1:53:45
right click debug
1:53:51
so let's wait till it start debugging so now the server is started can i go to
1:53:58
login let me hit this login again okay again same issue can i remove this process login from
1:54:04
here now let's do enter now here i will do one thing
1:54:10
i'll just do a b which is my valid username and ob one two three four five six enter
1:54:18
okay now flow came to here now let's do a region we'll go to the dow method let's do a step over step over step over
1:54:25
now let's see this time we're getting an issues or not so it is taking some time to retrieve the data
1:54:31
so are we getting the data back customer data can we expand the customer unknown value
1:54:38
why is that object collected exception occurred while retrieving the value i don't know why we're getting that okay
1:54:44
is this thing is getting us the data back control shift i okay can i do a step over okay can i do
1:54:51
a step over customer hover over here okay we're getting the data back here no problem okay so that method that means it is
1:54:57
actually working good the timeout is also not working maybe the timeout that i have increased is for
1:55:03
server running is not for the server debug stuff not a problem that's not this that's fine i'll do okay
1:55:08
so if i go to the find customer by customer name guys so anyhow the code that i have changed it here so
1:55:14
these things are working good the way i am knowing it because it is returning me the valid customer data
1:55:20
okay i'm getting my customer data just right here in this case if i'll do step over okay then obviously
1:55:27
this this customer does have some value so the null will be you know this this this will be skipped and obviously
1:55:34
the other stuff will work accordingly let me do resume things are working fine right because of our code
1:55:39
chains but there will be another issue we'll have i'll show you that so what about if i'll do
1:55:47
a b some invalid user and if i'll do login can i go to
1:55:54
my root url and submit my form again let's say some invalid user and some invalid password login now let
1:56:01
me do resume all right so now we are getting the value from here some random name if i'll do a step over
1:56:07
step over and now this customers this data we won't be having right if whenever we'll
1:56:13
do a step over this customer's data we we will have a list but that's this is an empty list right but the code
1:56:20
that i have written here this is gonna get me some exception because obviously inside this list there is no
1:56:27
value present but i'm trying to access the zeroth index where the data is not available because
1:56:32
inside the customer there is no zeroth index available now this is gonna uh throw us an another
1:56:38
problem so if i'm gonna do step over see we got another issue right now if i'll do step over and if i'll do resume
1:56:45
if you'll see the console we'll get some other exception index out of out of bound exception index 0 out of
1:56:51
bound exception because the length is not there but still we are trying to access the value from the array so we are obviously getting an
1:56:58
index out of bound exception so that's that's another problem right now let's fix this out okay
1:57:04
so i'll do one thing this particular method right now whatever the list i'm getting here
1:57:09
this list only i'll be returning here so i'll be filtering out later okay the method which is gonna be
1:57:15
calling this particular method inside that method only will do filtering so right now i'm gonna return these
1:57:20
customers whatever the result that we are getting while doing this query this particular result all
1:57:26
the customers will be returning this right here as a list obviously inside this customer only one data will be there so right now this
1:57:32
particular method return type also we need to change so we have to change it to list of customer okay so i change it to list
1:57:38
of customer control s right now let me do the terminate let me go back to my java perspective
1:57:43
and let me make it full screen okay so right now we are getting another problem here so why we're getting the issue this
1:57:49
right here because right now customer dow impl is implementing this customer dow but
1:57:55
inside this customer dao if we'll go to here inside this we are returning a customer because this
1:58:01
particular method should return as a list of customers so here also the method signature also we have to change so we have to change
1:58:08
it to list of customer now ctrl s
1:58:14
import the list control shift o to import and import the right one things are
1:58:19
fixed here things are fixed here right with the query whatever the data will it is gonna
1:58:25
return that data only i'm directly returning to this control s so right now i'm gonna close this okay and i'm gonna
1:58:33
close this okay now here we got a problem customer user data service i implement because here we are making a call
1:58:39
right so this find customer by customer name is gonna get us what if i'm gonna click here it is gonna get us a list of
1:58:45
customers right but see here here only where we are handling the wrong return type right we
1:58:51
have to return we have to handle it as a list type ctrl s now if i'm gonna do control 1 on this
1:58:57
assign statement to a new local variable now it is gonna return me the customers
1:59:05
data right i'll say it customers because i know even though there is one customer inside this
1:59:10
as it is a list i'm i'm just saying it customers perfect now here in from this customer we have
1:59:16
to get the data and we have to refactor all this code okay how we're gonna refactor it first
1:59:21
of all for the null check okay how can we do the null check this is the list right i'm gonna say
1:59:27
inside the customers inside the customers if the size of the customer is less than
1:59:34
can i do customer.size if there is no data is there inside the customer list if the
1:59:40
size is less than zero can i say that if the size is less than or equal to zero
1:59:46
obviously it will be um you know or i can say less than one that means if the size
1:59:53
of the collection is less than one that means this customers if this particular list is does not even
1:59:59
having one customer or i can say simply say i can simply say if the collect
2:00:04
customers is is empty right it's gonna return me a true or false if this particular customer
2:00:10
does not have any record present or any customer present inside this particular list so if the
2:00:16
if the list is empty obviously if the list is empty it is going to return me true so true if the list contains no
2:00:23
elements so this particular if clause will only be executed when the customer is
2:00:28
the customer list is empty and if it is empty then we'll just throw an exception throw
2:00:34
new username not found exception okay and we'll say username is not there
2:00:40
in our database okay and right now this particular thing is fixed we'll test this out with a
2:00:45
debugging so here we'll just modify the code the username will be what
2:00:51
right now i can say customers okay from the customer i'll just get the first index get of zero
2:00:58
then i'll say get username then i can do the same thing customers.getof0
2:01:06
then get password then again i can say customers dot get top zero of get roll
2:01:13
now this is gonna fix that so i'm i'm i'm getting the customer data from the first index because i know
2:01:19
you know zero is gonna be my uh you know first index in my list right so whenever we'll be pasting the data
2:01:25
inside this customer only one record will be there so i'm blindly getting the data from the zeroth index
2:01:31
right and i'm returning the user detail let's see whether this thing is working or not right now control s
2:01:36
now let's try to test this with a valid and invalid scenario let me do right click debug as
2:01:43
and i'll just do debug on server i'll do next and i'll do finish let's see right now
2:01:50
what is going to happen so okay debugging started
2:01:56
let me give the valley data here of e and ob one two three four five six this is a
2:02:02
valid data login uh i'll just switch to the debug perceptive and you'll see that
2:02:08
okay i got the data in the load you just by username method now if i'll do a step over here so it is
2:02:15
going to the dow method so obviously i know the dow method is gonna return me a customer
2:02:20
back so i'll just do step over step over and once the record has been pasted so my flow will
2:02:27
come to line number 28 it's gonna take a time whenever it's going to do a db query and obviously
2:02:32
i'll get a customer data back and you can see right now i got a customer data
2:02:38
i mean customer record is present here if i'll open this up okay now i'm getting the data back you can see
2:02:43
this is the customer data which is getting paste from the database perfect now if i do resume it will
2:02:49
okay why did that hit a resume because once i do a resume i don't have any other breakpoint
2:02:55
so the flow basically released and basically the login happened
2:03:00
i mean you can see the login happened here let me do home and let me do a log out sorry guys let
2:03:06
me just try this again obvi ob123456
2:03:11
login okay now the floor came to here again load users by username let me do a resume it will go to the
2:03:17
next breakpoint find find customer by customer name now let me do step over step over step over this
2:03:24
particular line is gonna get i mean take some time to get the data from the database it is going to come
2:03:29
back to the line number 28 so we got the customer data back from the database do a step over again
2:03:35
the flow came to load you load users by username method step over again so obviously that we got
2:03:41
a customer data we got a customer record from the zeroth index you can see the customer data is available just right here address email
2:03:49
uh name password roles everything is there so obviously this is empty it's gonna
2:03:54
return us false control shift i on this so this customer dot is empty is gonna return as false
2:04:00
if i'll do a step over again so now this if clause has been uh you know ignored and if i'll do a
2:04:06
step over again so i can see okay it's again timed out you can see right now the user detail
2:04:13
will be created so customer.get0 of username you know right custom inside the customers
2:04:20
we have only 0th index from the 0th index we are getting the username if i'll hover over the customer if i'll
2:04:26
go to the zeroth index can i go to that and if i'll go to the username username is what username is avi
2:04:35
so obi will be paste and this particular username will be set with obi so similarly from the zeroth index the
2:04:41
password will be paste the role will be paste and it will be building my customer step over step
2:04:46
upper step over now the user detail is built now we got all the data set just right here you can
2:04:52
see username is of the last password is right now it's making it protected and you know i mean the role is admin
2:04:58
and things like that now the things are working fine let me do a resume now the login should happen
2:05:04
now obviously it is timed out right that's why the login did not happen i can show you if you are not believing it i'm skipping all the breakpoint i'm
2:05:11
skipping in the sense the breakpoint will not be executed whenever i'll be you know padding this particular thing
2:05:17
again if i have to run this again if i'll do a v and ob one two three four five six enter it is
2:05:25
logging in if i'll be going to home it is going into home if i do log out i'm coming out of the flow okay so
2:05:32
this is this is right now working good now let me activate the breakpoint right now i want to do one more debugging
2:05:37
with some invalid scenario imagine this data is right now not in the database do i login okay now this particular find customer
2:05:44
by customer name this particular statement will be executed now let's see what is the query is returning step over step over step over
2:05:51
now the query is gonna return me what the query is gonna return me if i'll
2:05:56
hover over here the query is gonna be returning me a empty array so if i'll do step over
2:06:02
again step over again now this is gonna be a empty list if it is empty list this course customer dot is
2:06:09
empty is right now it will be true and now it is going into i mean username whatever the username
2:06:15
that we are getting is this one is not there in the database this particular exception
2:06:21
will be thrown into the console right so if i'm gonna do step over now the exception is thrown now if i do
2:06:27
resume i don't need to see whatever is happening after that i'll just resume the things now let's go into our
2:06:33
login form and you can see i'm getting invalid login or password in a database oh sorry in our in in a
2:06:40
stack trace are we getting something here so this is the call stack
2:06:45
this is the call stack where is uh the exception i just want to see that exception where
2:06:51
it is causing that exception so can i clear this out and let's try this again let me skip all the
2:06:57
breakpoint i know everything is working good so let me skip everything and let me just
2:07:02
hit invalid username invalid password to a login so are we getting any exception that or
2:07:09
that exception is getting handled internally so we are
2:07:14
not getting any exception printed in the console but i think we should get that exception triggered isn't it
2:07:20
because here only we are throwing an exception that username not found this particular
2:07:26
exception should be triggered right now what is happening guys now spring is internally handling this exception
2:07:32
and basically in the login page we are seeing that invalid login and password that's fine because this is this is the thing that
2:07:38
we have written in our jsp page obviously this is throwing an error and that error we are handling so
2:07:43
end user right now he is not knowing that there is any exception or i mean we are not throwing some
2:07:49
java specific exception to the front end whether we are handling that exception when we are throwing it internally we
2:07:55
are handling this exception the user not found exception internally we are handling it but one thing is that i believe that we should
2:08:02
see that exception in the consolidate list in our developer console we should be seeing that can i try this again can i
2:08:09
close everything go to login invalid data invalid name
2:08:14
do a login well it's not printing anything in my console
2:08:19
okay that's fine that's fine but you know at least how to fix this particular thing right all right so i did a little bit of
2:08:25
code changes in the customer tao i have changed the method signature okay
2:08:31
and in the implementation here also right now i'm using query and instead of query for object returning a
2:08:37
customer back customer list back so now this find customer by customer name is returning us a list back
2:08:44
and obviously right now whoever the method is calling this find customer by customer name which is basically our own
2:08:50
user detail service how do you know uh who is who is basically calling this particular method do a right click
2:08:56
and go to open call hierarchy you can also hit command shift h
2:09:01
or you can just click on this open call hierarchy so you can see that which method is basically calling this
2:09:07
method do i right click go to open call hierarchy hit control shift h or you can just click on this in your
2:09:14
console you will see that this find customer by customer name method is getting called by
2:09:19
load user by username method right okay so right now this particular class customer user
2:09:25
detail service impl this particular class got a method called load user by username method this
2:09:30
is only calling that method click over here you will go into that particular classic here only you know right here only we
2:09:37
did make a call this is your own customer user data service input class and here we got a load user by username
2:09:42
method this is what it is saying inside the customer user data service simple load user by username method
2:09:49
you are basically calling this particular method this is a very important shortcut guys
2:09:54
because whenever you got a doubt right who is calling this method who is calling that method do a right
2:10:00
click go to open call hierarchy okay and that is gonna tell you which method is basically
2:10:06
calling this method right in a big project it will be very difficult for you to understand right which method is calling
2:10:12
which method so you can use this shortcut right anyhow here only we have just make a
2:10:17
changes of this one list of customer we are right now returning and we have modified
2:10:23
our if clause that's it that's the fix that we have done
2:10:33
all right guys so before i stop this recording i just want to tell you one more thing i told you right the authentication
2:10:39
provider implementation is dow authentication provider now the authentication provider
2:10:44
is internally use the user detail service and the password encoder to authenticate the things
2:10:50
now you must be thinking available spoke about the user detail service and we have understood the load user by username method
2:10:56
but when is the password encoder method is getting called i told you right dow authentication
2:11:01
provider only calling the password encoder and dow authentication provider only
2:11:07
calling the user details now from the user details it is passing all the user data the way we have given the user data
2:11:13
so if i go to my eclipse here you can see our load user by username method is giving us
2:11:18
user details and now if i'll go to that particular presentation so here using this it is gonna get the
2:11:25
user data now once it has retrieved the user data the dow authentication provider
2:11:31
internally gonna use your password encoder right let's not get into that but i just want to show you
2:11:36
that okay you should not have any doubt that the dow authentication provider only calling this one and this one by itself i don't want to
2:11:43
go into so much of you know coding stuff right now just want to show you one simple thing with
2:11:48
debugging okay so the next five minutes or ten minutes if you are not going to
2:11:53
correlate a lot of different things together then do not even worry for the next four
2:11:59
hours or five hours we gonna only talk about these things we will be start looking into these
2:12:05
particular methods and components in very details so i'm going to just show you an example
2:12:11
if you have some curiosity to know that how your dow authentication provider is actually using the user details and
2:12:18
the password encoder together and just to trust me on that particular sentence i just want to tell you that
2:12:24
that you know the debug point is going to the password encoder in real and that's the only intention do
2:12:30
not get hooked off with the code and don't try to think okay what the heck is going on i'm not able to connect
2:12:36
uh don't worry we'll be going very smoothly and detailed in the future videos this is just to give you
2:12:42
the clarity is that the dao authentication provider is basically uses your user data service and the password
2:12:49
encoder to authenticate a particular user that's coming up next okay so this thing if you want to
2:12:56
ignore you can ignore but this is a very interesting thing right you know right the load user by username method is getting called by your data
2:13:02
authentication provider how do you know this how can i know who is calling this method can i do
2:13:07
right click can i click on open call hierarchy control shift h who is basically calling this click here
2:13:14
now can i see it in the console see this particular method is getting called by
2:13:20
a lot of different things but the one that i am interested with this one retrieve user and retrieve user
2:13:26
is there where the authentication provider so inside the dao authentication provider
2:13:32
we should have a retrieve user method and that retrieve user method is calling our you know our load user by username
2:13:39
method if i'll come over here and you can see i'm inside dao authentication provider class
2:13:45
and i got a retrieve user method and this is the line where the load user by username method
2:13:50
is getting called i told you that before and if you'll see this dow authentication provider is also calling
2:13:55
your password encoder let's not do a lot of you know experimentation but simply i'll do control safety i'll
2:14:02
open my password encoder just to make sure that uh i should have a no password encoder
2:14:08
right ctrl shift t ctrl t on this go to the no op password encoder i know that right the password encoder
2:14:15
matches method only basically match my use user password that that the user is giving during the
2:14:21
time of login and the password it will be needing from my database and the raw password and the password
2:14:27
which is saved in my database will be compared and this matches method will be doing that so if someone is calling the password
2:14:34
encoder also the call should be coming to here so now i'll activate all the breakpoint i'll show you one thing right
2:14:40
now can i do one thing can i go to um i won't be doing anything so there
2:14:46
are so many things that open let me close everything so now authentication provider also i'll close
2:14:52
it so i'll just go to here i'll just show you one thing that that particular diagram it should be
2:14:57
printed in your mind the authentication provider will call the user detail service load username method and also it will use the
2:15:04
password encoder matches method to match the password so i just want to show that the flow is going to there and there or
2:15:10
not right how they have written the code i don't give a damn about it right now okay and you should not also
2:15:15
so let's not go mad let's only you know do that for our curiosity i'll open up my eclipse i'll go to my breakpoints
2:15:22
now there is a breakpoint in my password encoder there is a breakpoint in my um customer
2:15:29
dow i don't need the breakpoint here i can just simply uncheck this for dao for for find customer by
2:15:35
customer name method this is this is gone i don't need this one i can remove this breakpoint now inside my user detail service i got
2:15:42
a breakpoint in my load user by username method okay not a problem if i double click here it will open that where i have the
2:15:48
breakpoint then i'll just do a simple debugging and i'll show you that okay so now the load user by username
2:15:55
method is here right and here i got a breakpoint in line number 27. let me do a valid login
2:16:00
and valid scenario and this is the last thing right so right now let me give a valid username of the
2:16:06
valid password of one two three four five six enter okay the first call came to
2:16:13
uh you know this particular customer user data service impl who had make the call the call is coming
2:16:20
from if you see here the load user by username method of customer user data service impl
2:16:26
the retrieve user only making the call the dow authentication provider retrieve user method is making the call
2:16:32
that particular line that i have shown you so now if i do step over step over if i do step over a couple of time once
2:16:39
you see that i'll go out of this particular function if i'll do step over step over step over
2:16:45
step over step over step over now here i'll get my user details now it will be given back to the retrieve user
2:16:51
method if i'll do step over okay you can see the flow came to here again which method is that just see the method
2:16:57
name retrieve user right so then a retrieve user only call that particular load user by using
2:17:03
a method that is confirmed and this particular one is basically inside your data authentication provider
2:17:08
dot class okay now if i'll do okay step over the retrieve user who is
2:17:15
calling the retrieve user and there is so many things we can understand now i i won't be going into that now
2:17:21
i'll just show you one more thing if i will do resume here right if i do
2:17:26
resume here then the call should go to my next breakpoint where is my breakpoint is there if you remember in my no pass
2:17:33
no password also here in the line number 40 the breakpoint is here right so if i'll
2:17:38
go to go to here to my dow authentication provider class and and if i'll do a resume and you will
2:17:45
see the call will go from here to here okay if i do resume
2:17:50
which line is calling i'm not telling you that if you want to see that if i'll do a step over step over you can
2:17:56
see retribution is getting called here this is abstract user details authentication provider class
2:18:01
so this is basically your dow authentication provider super class right so now if i do step over step over step
2:18:08
over step over now this this particular line number 166 will make the call to there you can
2:18:14
debug the code to understand it better but that's fine i just want to show you that this particular class abstract user
2:18:20
details authentication provider okay this class only will make a call to
2:18:26
the password encoder see the call is here in the no password encoder the matches method is getting called so
2:18:32
if i do resume right now your authentication will happen so just want to make sure one thing this dow
2:18:38
authentication provider only is calling this one and this one okay that's why i have written this one the
2:18:44
call is going through you know from this class to here and here and if you have one more doubt
2:18:52
like you know village if i will go to here you know village if this particular class is calling
2:18:59
abstract user details authentication provider.class this particular class is calling the password encoder then why you have
2:19:06
written here dow authentication provider is making the call to password encoder that's because if you'll go to the
2:19:12
eclipse this particular class is a super class to your data authentication provider to a control
2:19:17
safety search for our authentication provider see dow authentication provider has a super class two abstract user
2:19:24
details provider right and from here only the call has happened to you right so basically if you see i told you
2:19:31
in the dow authentication provider you have a method called retrieve user this retrieve user only
2:19:37
making a call to your user detail services right here who is calling the retrieve user how do you find it do right click and
2:19:44
open the call hierarchy click over here you will go to the call hierarchy you will see that
2:19:51
authenticate method is calling that authenticate method is present where abstract user data's authentication
2:19:57
provider what is this abstract user details authentication provider if i'll go up the authentication
2:20:03
provider superclass is abstract user details authentication provider if we'll go into this inside this class there is another
2:20:09
method called authenticate we will learn about it very deeply later so now inside this okay
2:20:16
inside this one the retrieve user method is getting called right and this retrieve user method is
2:20:22
getting called here and you can see this retrieve user method is getting called from the authenticate method
2:20:27
and inside this it will come to here this particular you know guy this
2:20:33
particular method is making a call to your password encoder so if you do debugging it will be pretty clear for you the way
2:20:40
i have done the debugging for couple of times you put the breakpoint and do the debugging it will be clear so just want
2:20:45
to prove this particular point that i am telling and if you don't want to you know go in depth skip it that is not
2:20:53
a problem [Music]
2:21:14
all right so in this particular session we'll be learning about a new thing called authentication provider so the
Proving DAOAuthenticationProvider use’s UserDetailsService and PasswordEncoder internally
2:21:20
goal of this particular episode is not to teach you how to build a particular authentication provider
2:21:26
but just to make you educate about what authentication provider is and how
2:21:31
to basically use it in the later episodes we'll learn more about the authentication provider will
2:21:36
be creating couple of authentication providers will be writing some complex logic uh to make the authentication done in
2:21:43
the authentication provider itself but in this episode i have i've also noticed that
2:21:48
while doing some copy paste i have created some buggy code and there are some bug is also there in
2:21:54
the code but actually i have did not run this particular code much so the next 40 minutes or 45 minutes is
2:21:59
just to make you understand what authentication provider is really is and of course will be do
2:22:04
code on authentication provider more and more in the later or in the following sessions okay
2:22:11
let's get started with this particular session hope you're enjoying the course if yes leave a comment below
2:22:16
and say yes i'm enjoying this course but if so far you got bored already just let me know that avilas this is
2:22:24
horrible i cannot tolerate this particular course anymore oh that's gonna break my heart anyhow
2:22:29
so uh but without wasting your time more let's get started with this particular session and i'll see you in the end of the
2:22:35
particular video
2:22:50
okay as i told you right from the next week maybe we'll be starting something new
2:22:55
okay this week our aim is gonna be to understand the spring security architecture
2:23:02
and i feel that you guys are on the track right now uh just a lashed push okay you guys are
2:23:09
on the track uh something like you know i i will be just making you go through a little bit of code this
2:23:15
week and we'll be creating some custom classes and i'll just let you know how the things basically works internally
2:23:22
right maybe sometime they ask you these questions in your interview so i i will not rush we have four or
2:23:30
five more days this week so we'll go step by step and uh let's
2:23:36
build the complete architecture and how the internal stuff works this week okay but
2:23:43
before we go forward on last friday i remember we have written our own user
2:23:49
detail service and right now if i remember in my db
2:23:55
i got a username which is avi his password is avi one two three four five six maybe
2:24:03
you know we can start loading let's see if everything is working fine or not
2:24:10
and this is going to be uh really crucial guys you know this week uh just you know make sure to
2:24:17
do some practice and you know by the end of this week if you
2:24:23
are on the same page then we are done right i mean we are almost good on spring security and the
2:24:29
rest of the things like jwt oauth these things will we can implement it here in our spring
2:24:35
busy but let let's keep it uh for our you know spring boot course and whatever
2:24:40
will be remain after that we will just cover that on angular or whatever the front-end stuff that we'll be learning
2:24:45
after that but these things are really basics from now on whatever you will be using whatever
2:24:51
let's say you will be implementing jwt you'll be implementing oauth or whatever whatever the architecture that we'll be
2:24:58
going through this week uh everything is going to be same okay maybe we will be learning some more
2:25:06
advanced thing after this but this is the foundation the way i told you spring core if you if
2:25:12
you will learn that will be helping you for the entire spring framework because if you don't know what is
2:25:18
dependence injection if you don't know what is yota wearing you cannot understand spring isn't it
2:25:23
just like that these are the basic stuff if you don't know what is user digital service if you don't know what is authentication
2:25:29
manager authentication provider obviously i didn't tell you about these things if you don't know about these things then understanding spring
2:25:35
security will be a little bit tricky okay so you know we are almost done we
2:25:40
have completed around 70 to 80 percent and just last 20 percent so let's give it a final push
2:25:46
maybe in this week i'll be showing you a lot of code if you don't understand them that's fine you can take your time you
2:25:52
can go your home and i mean you can go to your home then after that you can start you know debugging your code and you
2:25:58
will be finding everything and everything will be making sense to you but let's talk about some theory today but before that let me see what we
2:26:06
have done so far so last friday if i remember i'll go to the
2:26:14
service we have created our own service okay and this is the service that we
2:26:20
have created to load our username this genuine stuff
2:26:25
i was explaining to someone else maybe i can close it okay now it's gonna make a lot of sense
2:26:33
everything is familiar to you guys okay so this is the code that we have written
2:26:38
now we have written our own user detail service which is customer user data service impl
2:26:44
we have overwritten the load user by username method because if you remember inside user detail service we had a
2:26:51
method called load user by username this is the method that we have overridden
2:26:56
last week and you know we have given a kind of implementation and we are returning a user details
2:27:03
right just right here and this user details is basically the user details that you guys have told me to prepare
2:27:09
where i'll be pasting the uh actually i'm doing a dow call here if you guys remember customer da or dot
2:27:15
find customer by customer name once you get the customer from the customer you are getting the username
2:27:21
password rules and you are doing a build you are getting a user details then
2:27:26
that's the user details you are returning right here so this is basically your load you just by username method
2:27:32
it is going to return you a user details a user detail object so that whenever someone is trying to
2:27:38
log in let's say someone is trying to log in here of the v12345
2:27:44
right now once he does a login obviously the flow will go to here to this class right now the flow
2:27:50
will not go to jdbc user details manager or in memory user details manager
2:27:55
it will go to our own custom user details manager or our user details service where i have
2:28:01
already done our load you just by username method and we have given our own implementation right here that okay
2:28:07
this is the way you just load the user okay and this is the kind of discussion that we had on
2:28:13
friday and also i told you guys that i have shown you kind of a diagram uh do you guys
2:28:19
remember before i show you that diagram this load user by username will be called by whom
2:28:26
who is that guy who is going to call this load user by username if you remember internally someone is
2:28:32
going to call this method right do you remember that interface name application
2:28:37
user details manager no authentication provider i told you right
2:28:43
i have given the diagram here right authentication provider yes
2:28:49
is the interface i'm gonna i'm gonna repeat it so many times don't worry if it is not making sense right now i'm
2:28:54
sure by this friday everything will be making sense and don't skip any classes
2:29:00
and make sure to do practice okay so authentication provider is going to internally call the user
2:29:07
detail service and here we have our method what is that method maybe load user by username maybe i can
2:29:15
write it up so that it is going to be easy for you so if you remember we got a method here
2:29:22
load users by username method right so this is the method that
2:29:29
we have written or overwritten right here in inside the udital service we have
2:29:35
written our own user detail service we have this method so now this method
2:29:40
is going to get us the data load you just by username so authentication provider is basically
2:29:46
an interface that we have in spring security framework the job of the authentication provider is to
2:29:52
authenticate the user now we have an interface i told you right control safety
2:29:59
authentication provider okay now you can see there are two
2:30:04
interface one is coming from mysql one is coming from or spring framework
2:30:09
security dot authentication go to there here we got two methods one method is
2:30:14
called authenticate method and one is one method is called supports method i'll be telling you the uses of
2:30:20
both of the methods but one thing is that this is the guy called authentication provider which should
2:30:28
help us to to authenticate an user okay let's say someone is trying to authenticate someone
2:30:34
someone is trying to uh you know going to provide your username and password
2:30:40
then this is the guy authentication provider which is going to help you to
2:30:45
authenticate a particular user right now i told you this authentication provider is what
2:30:51
is an interface we also got a implementation class for this now if you see there are a few
2:30:57
implementation classes but the one that i told you that day is called dow authentication provider
2:31:04
okay so authentication provider is the interface it got two methods called authenticate
2:31:09
method which is going to return you a authentication of okay authentication provider got two
2:31:15
methods one is called authenticate method which is going to help us to do the authentication
2:31:20
and also one is called supports method so now i'll just tell you a few things
2:31:26
before we go further now you other already know the authentication provider got a implementation class called
2:31:32
authentication provider this class internally calls the load users by username method to
2:31:38
authenticate and user but before we go for that and before i start talking about all these things
2:31:43
let's understand about this guy a little what is this authentication provider what is its role okay so maybe i can
2:31:49
create a new uh slide here now imagine guys what is the work of that authentication provider the
2:31:57
first thing is that let's say you got an app okay now in your app you got different
2:32:03
types of login option the first login option is using user name and password okay
2:32:11
let's say you are telling the user that hey give me your username and password and by providing the username and
2:32:16
password someone needs to authenticate and for this basically you can write
2:32:21
let me copy an arrow here for this you can write a authentication
2:32:27
provider let's say you can write authentication provided just like this let's say what is that you can call it
2:32:34
to anything let's say my form a login
2:32:41
authentication provider okay now here if you are going to write the authentication provider just like
2:32:47
this maybe i can resize it just understand the concept then we'll talk about coding
2:32:54
okay now my form login authentication provider now obviously if you're writing a class like this it
2:33:00
needs to you know implement an interface called authentication provider so i told you right we have any class
2:33:08
we'll be writing we need to implement this interface and this interface does have two method
2:33:13
authenticate method here we need to write the authentication logic and we got a supports method i'll tell
2:33:18
you about what what do you mean by this supports method now let's come back to here now here imagine we'll be writing
2:33:24
a class we'll be overriding that authenticate method this method this method will override
2:33:31
and we'll write our logic right there to authenticate and user okay same thing now imagine
2:33:38
you got another option now your client said okay not by only using the username and
2:33:43
password if the user wants to unlock or authenticate himself
2:33:48
by giving the thumb impression okay by giving the thumb impression
2:33:55
then also you will be able to authenticate the user you know right right now you guys are having phone
2:34:01
you are putting your finger i mean thumb you are just putting your fingerprint and obviously you you'll be able to
2:34:07
authenticate okay so now let's a similar kind of feature you want to give at that time this will not work right
2:34:15
because right now imagine imagine a scenario a common scenario right now spring framework is using what
2:34:21
i told you know this thing authentication provider we got this guy that is the implementation we
2:34:28
already have called dow authentication provider this guy is internally using load users
2:34:33
by username method to paste the data from the database now in the database what you are having
2:34:38
you are having your username which is avi and password which is obvi one two three four five
2:34:44
six okay now imagine now the natural flow is what is already implemented by spring
2:34:49
framework just like you know this authentication provider do control t you got a method called
2:34:55
dao authentication provider if you'll go here you can see that we should have uh you
2:35:01
know this dow authentication provider should ex should implement authentication provider but it is not
2:35:08
implementing because this class is extending to another class may people go to this abstract class
2:35:13
here you should be implementing the authentication provider and here if you do control
2:35:19
o you can go to authenticate method you can see there is authenticate method this is the method i was telling about
2:35:26
we got our authenticate method it is returning us authentication object what it is doing we'll be looking into
2:35:32
that later but now the now the thing is that our this class which is called
2:35:37
dow authentication provide what is that class if this is the abstract class this class is basically extended by the
2:35:45
other class go back this one down authentication provider this dow authentication provider is the
2:35:51
implementation for the authentication provider now if we'll go to this uh
2:35:57
abstract class which is basically extend by the other one it got a authenticate method the one method that we are basically looking for
2:36:03
now here they are doing what i told you know they have a retrieve user method if you call in this retrieve user now if
2:36:11
you see in this retrieve user told you last time we got this is abstract method if i'll
2:36:17
go to the implementation of this history method see this is the retrieve method that we have and here they are doing something
2:36:24
this line i show you last time okay load users by username okay they are loading the users by
2:36:31
username from the user detail service now maybe the user data service can be
2:36:36
in memory user retail service maybe jdbc user detail service may be your own custom user data service
2:36:43
right now if i'll click on this user detail service now we should go to uh see in memory we have jdbc user
2:36:50
detail service we have and customer user detail service impl this is the one that we have created right if i'll click here
2:36:57
now this is the method that we have created on our saturday this is the method which is which is getting called and this method is doing
2:37:04
what it is basically finding the user from the database so right now load users by
2:37:09
username method is basically helping us by finding the user from the database we are doing a dow call
2:37:16
it is basically getting the user from here and by that way our authentication authenticate method
2:37:22
of dow authentication provider and this dow authentication provider is basically i told you
2:37:28
this is the implementation class of authentication provider this is how the authenticate method that
2:37:34
we have here what is that now authentication provider we don't have authenticate method here
2:37:39
because it's extending to another class go there do ctrl o and authenticate
2:37:45
okay now here this is the way this authenticate method is basically helping you to you know
2:37:52
authenticate the user because internally behind the scene we have given the implementation to this
2:37:57
authenticate method don't see all this code and don't get confused right now just remember right now
2:38:02
you see the diagram authentication provider is the interface the authentication provider is the
2:38:08
implementation class right now dow authentication provider internally calls our load users by username method
2:38:15
to load the username uh to our application and this here we have written the authentication logic
2:38:21
and internally it uses this class to load the user then basically checks that okay if the user
2:38:26
is valid then authenticate him if the user is not valid then don't authenticate him right this is the normal flow okay
2:38:33
now uh okay now let's come back to the previous topic that i want to discuss now imagine now imagine the right now
2:38:42
this the thing things are very simple for us now see we got a login page someone is giving
2:38:49
username password trying to login okay we got his username and password in our database
2:38:54
so we are basically fetching his detail from the database fine but what about if someone want to
2:39:00
wants to authenticate by using a term impression then that particular class will not work right you have to write your own
2:39:06
authentication provider at that time you have to write one more authentication provider
2:39:13
let's say from the impression authentication provider
2:39:21
okay now let's say your client is saying okay uh do one thing give me one more way to
2:39:27
authenticate an user why not why not tell the user to authenticate by using
2:39:32
tracecam or something okay just try to authenticate in user the user will just
2:39:38
open his camera will show his face uh maybe you will just uh you know unlock the phone
2:39:43
or you'll just unlock the website for him okay because the user will be authenticated so one more way of
2:39:49
authentication you can do by face cam or by face let's say by face
2:39:57
or by face cam okay so now you can do for this these two authentication
2:40:03
provider will not work you cannot go there in the database and you cannot check like okay whether the
2:40:09
user face is available or not okay and the thumb impression provider will not work maybe you need to create
2:40:14
one more provider for this that's called let's say this cam let's say facecam
2:40:21
provider tascam authentication provider okay why i'm telling you all
2:40:27
these things i'm just letting you know that we may have different types of authentication
2:40:34
provided and the authentication provider job is to authenticate the user
2:40:40
okay how it will be authenticating the user by using the authenticate method so what you will be doing
2:40:46
maybe in your class you can create i will be just deleting all these things just letting you guys know
2:40:52
so i can go to i can create new class let's say facecam
2:41:01
okay authentication provider okay i'll putting everything
2:41:07
inside com dot selenium express dot uh authentication
2:41:13
providers package okay now imagine there is a class and in this class i'll be doing what
2:41:19
i'll be implementing implements authentication provider okay
2:41:25
now here obviously it will complain in the authentication provider we got two method one is called
2:41:30
authenticate method one is called supports method okay what is this supports method right
2:41:35
now i'll be telling you now if i'll be going back to the this particular class obviously this will be giving us problem
2:41:42
we need to implement the unimplemented method now our facecam authentication provider is ready here we'll be writing the logic
2:41:49
okay write the logic to authenticate
2:41:57
the user by uh using the user's
2:42:03
face or something okay uh forget about this logic okay how we'll be writing all these things forget about this thing
2:42:09
and what what about the supports method the supports method will help you to check
2:42:15
what kind of let's say in a application as i told you let's say think about your phone your
2:42:22
phone has various features to unlock like you can unlock your phone by giving username password
2:42:28
you can unlock the phone by giving thumb impression you can unlock your phone by using
2:42:33
facecam just similar thing we can give a similar option to a website right okay you can unlock the website
2:42:40
by by giving the facecam you can authenticate yourself by giving the thumb impression you can authenticate yourself by giving
2:42:46
the username password so maybe we will have different different authentication provider for our website
2:42:52
okay so now this supports means we need to check let's say when when basically someone is
2:42:59
trying to authenticate whether this authentication provider is eligible to authenticate
2:43:05
that request by using this provider or not we will be doing that by using this supports method
2:43:10
let's say right now here we can just do it something like authentication just keep following me
2:43:16
i'll be telling you this is the only thing that you guys need to understand after that everything will be easy for
2:43:21
you so i'll be repeating these things so many times so just just give your attention for the next few minutes then you know
2:43:28
next to tomorrow again i'll be trying to repeal the same thing so authentication
2:43:33
dot i can do authentication is this guy and i can do dot equals
2:43:40
okay and i'll just what is my authentication provider name this is this one is the authentication provider
2:43:47
name so i'll say facecam authentication provider dot class so imagine this is one authentication
2:43:54
provider okay now i can create one more authentication provider let's say i'll be creating one more
2:43:59
authentication provider here control v and this is going to be thump authentication provider
2:44:06
okay now here what is that this guy okay now here write the logic
2:44:12
to authenticate the user by using user's thumb impression your you just term
2:44:20
impression okay and now this uh thumb authentication provider will be
2:44:25
only be used when someone is trying to authenticate by providing providing his thumb impression this
2:44:32
authentication provider will not be used if someone is trying to authenticate by using the username password
2:44:38
because this logic that we'll be writing here this will be only be valid when someone is trying to authenticate
2:44:44
himself by providing his thumb impression okay so if someone is trying to authenticate
2:44:50
by providing his thumb impression then this supports method will check that okay is this logic should run or not this
2:44:57
logic should run only when the supports method will return true or false let's say right now someone will check okay
2:45:03
actually someone is trying to giving his thumb impression okay then the supports method will
2:45:08
return true if it will be returned true this particular logic will be running let's just similarly i'll just create
2:45:14
one last authentication provider just to give you a feeling like okay this is the work of authentication
2:45:20
provider maybe i can create one more let's say home or let's say username
2:45:29
password authentication provider okay i have one more
2:45:36
now here go to that username password authentication provider here what i will do write a logic to
2:45:44
authenticate the users by using users
2:45:49
username password that's saved inside our
2:45:57
database here what we can do now imagine someone is going to give his username
2:46:03
and password right now we have three authentication provider passcam authentication provider thumb impression authentication provider
2:46:10
and username password authentication provider right now someone is trying to give the username and password
2:46:15
okay when is try to login then what will happen obviously this is the provider i mean
2:46:22
every provider will be checked okay is this the provider need to be used fastcam authentication provider
2:46:27
now someone will check who is that someone i'll just tell you but someone will just run all this provider first this facecam
2:46:33
authentication provider well this is going to return you false because this guy is not trying to authenticate
2:46:40
himself by by giving his face okay so this will return you false then this one will run let's say thumb
2:46:46
impression authentication provider now again this supports method will check okay now this authentication
2:46:52
is basically not messing with the thumb authentication provider this someone is not trying to
2:46:57
authenticate himself by giving the thumb impression so again this is going to return you false okay now this will be running
2:47:04
now okay now this will be check again this supports method okay is if someone is trying to authenticate
2:47:10
himself by giving the username password authentication provider yes right now it is going to be return
2:47:15
you true may be a little confusing i'll be telling you how it is going to return you true just give me
2:47:20
give me a moment i'll explain you that but once it's returned true the logic that we'll be writing here
2:47:25
will be executed now this logic will do what it will go to the dv okay it will go to the db here it will
2:47:32
be pasting my username my password then we can write our logic here to validate the username and
2:47:38
password if the username and password is matched then basically we will tell the user that okay this is
2:47:44
a valid user then we can return the authentication object then the framework will process that object
2:47:49
and will make sure that okay the user is authenticated now all this conversation that i'm
2:47:54
having here just to make you realize that we can have a lot of different
2:47:59
authentication provider for our application maybe 10 15 20 way you can have
2:48:04
maybe 20 different way you want to want your user to authenticate right 20 different authentication
2:48:10
provider now all your authentication provider will run one by one and at last the right authentication
2:48:16
provider will be picked and that particular logic will be run by your you know run by someone i'll be telling
2:48:24
you who is that someone who is going to running that logic and after that your authentication will be done so
2:48:30
now is it making sense when i say authentication provider now see that one authentication
2:48:35
provider that same you know slide that we have discussed now authentication provider
2:48:41
this is the default implementation that spring has given dao authentication provider this guy work is to authenticate the
2:48:47
user right now spring only is giving one particular way to authenticate which is username and password
2:48:53
by giving the username and password but if you want no i want to authenticate by using the fastcam i want to
2:48:59
authenticate the user by giving the thumb impression we can leverage those things but right now this is the default one
2:49:05
the authentication provider and this default one is doing what internally it is using these two things
2:49:11
called user data service and password encoder together and this user detail service is basically
2:49:17
loading the user from the database and then you you know right we we have done all those things it is basically we are
2:49:25
basically testing the user from the database we are checking whether the user exists or not if the user does not exist we are
2:49:31
throwing a user name not found exception if the user exists then we are creating a user details object
2:49:36
and we are returning the user digital subject then that user details object will be returned to this authentication provider
2:49:44
and then authentication provider will process that user details object and then obviously something will happen
2:49:49
here i have not drawn those diagram and obviously that user details object will be processed and the user will be
2:49:55
authenticated now this is the basic uh flow that we have so far
2:50:00
so right now is it making sense when i say authentication provider dow authentication provider and these
2:50:07
two things these three things are clear or not maybe a long lecture i don't know if i bored you or not but
2:50:14
you know is it making some kind of sense right now what the role of authentication provider in a spring security framework yes
2:50:22
please yes yes uh one more question i just wanted once so i
2:50:29
see two way verification when we do login got you know
2:50:36
email on email you get otp otp i you just put that same thing or no
2:50:43
just go ahead and create one more authentication provider okay maybe this one will be otp
2:50:49
authentication provider okay so this is how it is important to
2:50:54
understand that okay if you understand this authentication provider's work how what is the work of that then you can
2:51:01
simply go ahead and create a class by implementing authentication provider to this right so this is
2:51:08
um using ot right we can also do that we'll be
2:51:13
creating one more one one more authentication provider okay but make sure all this
2:51:18
authentication provider will run now let's say you want to sorry it's become top
2:51:24
this should be over and the thing uh like use facebook or gmail or linkedin not
2:51:30
nothing more
2:51:38
we'll be talking about that later oh no i have not attended those classes no oh no no i have not covered it here
2:51:46
that is a different topic right because in that case if you are if you are going to
2:51:51
uh you know authenticate yourself by using your facebook account then the flow will not come to here okay
2:51:58
we will be talking to google server we'll be using google account or facebook account to validate the user
2:52:03
that's a different thing then google server will take care of that okay we'll be talking about that later
2:52:08
but so far this authentication provider stuff is making sense to you guys i mean i just want to know from each and
2:52:15
every individual yes uh are you have you when you joined
2:52:20
i don't know perfect philip you can ask me if
2:52:28
anything all right so we are good right yeah yeah ask me please okay if anything is there please ask me raju
2:52:35
you are okay till now okay yes you're cool you are good with this
2:52:40
yes sir okay perfect perfect okay i'll give you this slide maybe you can
2:52:47
refer this we'll just animate it later but right now just focus on um how the things works
2:52:55
maybe this one we will say authentication
2:53:00
authentication provider okay now i'll just make it
2:53:08
green or something okay there are two more things right now you understand authentication provider right
2:53:14
if you understand two more things then your spring security will over then we'll see then we'll just do the
2:53:20
debugging for two or three times then we'll be familiar with all the classes okay now can i come to here okay
2:53:27
authentication provider okay now now i think i can complete this diagram you can understand okay let me do one
2:53:34
thing can i just maybe all the text okay maybe i can create a
2:53:40
new diagram so let's talk about the theory only okay now let's try to complete this diagram
2:53:47
let me write user detail service let me decrease the font
2:53:54
and this one let me also decrease the font so we got two things user detail service
2:54:02
and password encoder okay i hope you guys are understand these two things okay we have
2:54:09
already written these two things of our own and these two things
2:54:14
are getting used by a guy called authentication provider okay
2:54:21
now authentication provider is an interface the dow authentication provider is one of the implemented class of
2:54:27
spring security if you guys remember again let's open that let me close the other thing
2:54:32
close others now we got one guy called authentication provider
2:54:39
this is the implementation we got two methods authenticate method here we'll be
2:54:44
writing our logic to authenticate and user then the supports method this method is
2:54:50
going to check whether the given authentication provider is going to support to uh you know authenticate a particular
2:54:57
user by the methods that he is trying to authenticate himself okay let's say by using otp or by using
2:55:03
face cam or by using thumb impression or by giving username and password okay so now
2:55:09
for now i spoke about one authentication provider that's called our dow authentication
2:55:14
provider and this dow authentication provider basically if you do control o people do authenticate you will not find
2:55:21
any authenticate why because it is exchanged to another abstract class and this abstract class only you know
2:55:28
having the authentication provider see this abstract class implementing the authentication provider and here if you
2:55:33
do control o you will be getting your authenticate method now if this authenticate method
2:55:40
is doing what internally it is calling some retrieve user see here it is calling retrieve user
2:55:47
method by by passing the user name okay now if you click on the retrieve user don't see all these things
2:55:54
you will be understanding what are these things but this retrieve user is basically helping us to retrieve the user
2:56:00
if we'll do an open implementation of this retrieve user you can see this is the retrieve user
2:56:05
method and this in this method we are basically getting our users
2:56:10
and here basically it is doing a call this dot user data service dot load user by
2:56:16
username so this is the guy which is loading the user and the retrieve user is basically belongs
2:56:22
to who which guy you see this retrieve user is basically belongs to dow authentication provider which is the
2:56:28
implementation of authentication provider okay so now this
2:56:33
this person is clear right authentication provider is internally is having a class called
2:56:40
dow authentication provider and they are inside the authenticate method it that authenticate method of dow
2:56:45
authentication provider is basically using user detailed service and password encoder to you know
2:56:51
basically a authenticated user now i told you right we can have
2:56:57
many authentication provider okay now otp authentication provider home login authentication provider term
2:57:04
impression facecam authentication provider then someone needs to be there right who
2:57:09
is going to call those authentication provider one by one okay now let's say right now
2:57:16
i can have so many authentication provider now imagine whatever the authentication provider we had
2:57:22
i can copy one by one and imagine i can have so many i can have you know otp authentication
2:57:28
provider i can have one more let's say control c control v here
2:57:33
maybe think like we we can have so many authentication provider classes right like um what we call that
2:57:41
face cam or uh you know term impression okay we can have so many
2:57:49
classes just like this now all these classes okay
2:57:54
all these classes will be run one by one and someone is going to check which one
2:57:59
is going to support which authentication provider is basically going to support that kind of authentication provider and
2:58:06
that guy is called authentication manager okay so there are two concept
2:58:11
one is authentication manager okay and one is called authentication provider the
2:58:18
authentication manager job is it is going to call all your authentication provider
2:58:24
one by one let's say right now i have 10 authentication provider this authentication manager is going to
2:58:30
call all those authentication provider one by one and it is going to choose the
2:58:36
right authentication provider in this case in this case if you talk about the default
2:58:41
spring security workflow right now we have not created any other authentication provider in our class right now i have
2:58:48
told you that we got three right let's say if i'll not be creating all these three then obviously we have this dow
2:58:54
authentication provider right now so authentication manager is calling the authentication provider now we got one implementation called
2:59:01
authentication provider and this guy is internally calling the user detail service and password encoder
2:59:06
to authenticate the user okay now that's fine now this is the authentication manager
2:59:11
now one more thing the next thing let me come back the next thing you already know
2:59:17
this is another flow right now authentication manager is going to call your authentication provider
2:59:23
okay so maybe i can just decrease the font so that i can place everything in one
2:59:30
screen authentication provider the authentication provider move it
2:59:38
move it and there you go okay so now the next thing okay so here first
2:59:46
whenever someone let's say this is your computer one sec i'll be just uh
2:59:53
get a computer from here where is the computer okay this is your
3:00:00
computer okay from here only you are trying to hit uh hit a request okay now here you are getting a user and
3:00:07
username and password screen or a login screen and basically here you are trying to
3:00:13
hit a request like you know you are giving your username and password you see here username and password and
3:00:20
you are doing a login right now the flow is coming to where first right now first with the flow i mean
3:00:27
where i mean whenever you're doing a login what is that particular thing to where this particular username and
3:00:34
password object is coming anybody remember i told you i told you that thing already
3:00:39
if you see here we got something here right what is that thing when you do a
3:00:45
login first this particular thing goes to where anybody remember yeah filter chain yeah
3:00:53
filter now that that that filter is which kind of filter right now whenever here i'm doing a form
3:00:59
based login right now which filter will be executed now see how many filters we have let's
3:01:05
say right now which filter will be executed
3:01:11
yeah use username password authentication filter which is that this one so this is the authentication
3:01:17
filter let's say if i'll be hitting the same thing if i'll be going to my postman and if i'll be trying to authorize then
3:01:24
which one will be executed basic authentication filter yeah so authentication filter is what
3:01:30
first handling your request so now i can create one more in a box like this
3:01:37
i'm running out of spaces uh authentication manager
3:01:44
okay this arrow i can just make it smaller i i would have created this particular
3:01:51
slide but i want to create it in front of you so that you will be acquainted with all these things okay now
3:01:57
first the flow is coming to authentication filter okay now imagine
3:02:04
we got a authentic now it's almost completed authentication filter is calling to
3:02:10
authentication manager now the authentication manager is calling to authentication provider now authentication provider is using
3:02:16
user detail service and password encoder to authenticate you guys okay now one more thing okay now imagine
3:02:24
whenever someone is basically giving username password he's doing a login a request will go to your server
3:02:31
basically what kind of request always goes goes between server and client whenever you hit this one
3:02:37
uh if i'll be hitting this url http request http request right so this is gonna be a
3:02:44
http request when someone is basically going to give username and password a http request will come to authentication
3:02:50
filter now this authentication filter will do what you know i'll just tell you this authentication filter is going to
3:02:58
convert that http request or that http object or http servlet request
3:03:06
to a object what is that object that object is called authentication
3:03:11
object now your flowchart is completed now we will be digging into these things right so this
3:03:19
will do what it will convert the http object or http servlet request
3:03:24
object to authentication object right now this authentication of the
3:03:30
imagine this there will be object will be created like this uh something just like this
3:03:37
or a green one i can create can i make it round
3:03:43
okay this one imagine this is the object right now what will happen
3:03:49
now this authentication filter first the flow will come to here the authentication filter will convert
3:03:55
that http object to authentication object now that authentication object will go from here
3:04:01
to here now this authentication manager will do what that will just send this authentication object objective here
3:04:08
now it will tell the authentication provider that hey can you please authenticate this particular object
3:04:13
now the authentication provider will say of course yes now in this case the normal case that we
3:04:19
are having right now it is using user details now user details is basically the user data service is basically
3:04:25
returning a user details uh object you can see here either class that we
3:04:31
have written okay now here here what kind of object that we are returning user details or user details
3:04:38
of that right this user details is basically getting converted to authenticate authentication
3:04:43
object in between i'll be telling you where so basically right now here it will be giving a user details
3:04:49
object that object will be converted to authentication object again now this authentication object will come
3:04:54
again to here then the authentication manager will say okay then this is already authenticated then
3:04:59
send it back to the filter the filter will say okay i'm happy about it the object is already authenticated
3:05:05
right now this filter will do what it will store this object to somewhere and the filter will do what right now it
3:05:13
will store this particular authentication object inside something and that something is
3:05:19
called what is that context authentication what is that uh context holder security context
3:05:26
holder security or i can say context holder
3:05:31
okay now this context holder will do what here inside the contacts holder this
3:05:36
particular object once authenticated will be stored so next time if the same user is again
3:05:43
hitting a request then obviously the authentication filter will say okay this particular object is we
3:05:49
already have a valid you know authentication object available for this particular user so he does not need to go through all
3:05:56
this process again i told you now once you are trying to authenticate let's say audrey and you're giving the password you're doing a login
3:06:03
okay the login is not happening i don't know why maybe some issue can i keep it again
3:06:12
ob123456 login now i'm logged in if i'll go to home right now you can see
3:06:17
i don't have to authenticate again if i click on change password i don't have to authenticate again why because right now i have been already
3:06:25
authenticated right now this filter is checking okay the user is already authenticated so this particular object
3:06:33
or you know there is some different process i'll be telling you about that but if you are not logged in first the
3:06:39
request will be hit to this now this guy will convert that http object to authentication object
3:06:45
now this authentication object will go to authentication manager the authentication manager will check okay so what kind of authentication the
3:06:51
user is trying to do okay is it otp or is it you know is it face or is it thumb impression or is it
3:06:57
username password based on that it will keep calling the authentication provider and it will pass this authentication
3:07:04
object to a valid authentication provider now the authentication provider will be using user digital service and password
3:07:10
encoder to authenticate this particular object once authenticated this object will be back to the authentication manager
3:07:16
now once it is done the authentication manager will give back the authentication object to the authentication filter
3:07:22
now once done this authentication object will be stored inside the context holder okay so that the next
3:07:28
time if someone is trying to authenticate this object or we we have already a valid authentication object
3:07:34
so no need to authenticate the same user again okay right now let's see that particular flow
3:07:39
again by debugging okay now i can do one more thing before i get started this is making sense so
3:07:44
this is critical tell me i don't know so far it's kind of okay
3:07:53
guys yes it is what a question i do have so
3:07:59
i do uh i do remember so i was having a morning session that time
3:08:05
you used to talk about delegate did him and delegate filter proxy oh
3:08:12
yeah we'll talk about that yes okay that's the same thing only here
3:08:18
only that particular thing will come but you know we'll talk about that later so right now but i thought we have three
3:08:24
to four authentication so delegator will come in picture and we'll delegate okay basically
3:08:31
the concept is always think like whenever a request is coming here
3:08:36
now it is hitting your spring security filter chain but it is not directly hitting the
3:08:42
spring security filter chain first it is hitting this delegating filter proxy
3:08:47
okay now delegating filter proxy will not do anything the name say it will delegate it will
3:08:53
delegate the request to print security filter chain now spring security filter chain this is
3:08:58
one of the guy this is one of the person from the spring security filter chain that is going to handle this kind
3:09:04
of authentication now first the request will hit delegating filter proxy and then delegating filter proxy will
3:09:11
delegate the request to spring security filter chain now one of the valid filter now imagine we got a lot of
3:09:18
filters here now in our case this filter will do the work basic authentication filter sorry
3:09:24
username password authentication filter okay but the request is not getting hit first here it is hitting the delegating
3:09:30
filter proxy and i told you that thing right whenever you go to your configuration whenever you go to your initializer
3:09:39
now here if you remember abstract security web application initializer if i click here now in this you know we
3:09:47
got a on startup method right why we have on startup method because this particular class abstract
3:09:53
class is implementing web application initializer and i told you this particular thing in
3:09:58
the spring mvc course that web application initializer if you're any class
3:10:03
if you're if that class is implementing this interface then this particular class will be automatically detected by yourself
3:10:10
by your server previously we used to write web.xml file but right now we're not writing web.xml
3:10:16
because in your web.xml file you used to write a lot of configuration for your server
3:10:22
right your server is used to read the web.xml file and we'll see that okay what are the information
3:10:27
available at that way it is going to configure okay just like that right now we don't have any web.xml
3:10:32
so this guy we need to initialize or this guy we need to implement once we
3:10:38
implement it we got a on startup method we have to overwrite this particular on startup method inside the
3:10:43
on startup only we got servlet context we'll add anything to this or black context dispatchers are late filters
3:10:49
anything added to this guy and at that time this guy will put all these things in front of
3:10:54
your dispatcher servlet or it can create dispatcher subway whatever you want to do just tell the tale to this or black
3:11:00
context i told you about these things servlet context is one per application and we'll be putting all this
3:11:05
information to the servlet context now servlet contacts will understand that okay these are the configuration the
3:11:10
developer wants to do or do or do for the application now why i'm talking about all these things because i told you security
3:11:17
initializer is extends to abstract security web application initializer if we'll go into this
3:11:23
then here we got a on startup method there we go we got a on startup method
3:11:30
they are basically inserting a spring security filter chain here if you control click here now we got a
3:11:36
delegating filter proxy now the delegating filter proxy i told you is going to do what
3:11:42
it is going to register your filter chain now if you click on the filter name you can see the default
3:11:47
filter name is spring security filter chain now let's go back to the on startup method again
3:11:53
there they are inserting spring security filter chain and the way they are inserting the
3:11:58
spring security filter chain by using this delegating filter proxy so this is the guy oh which is first
3:12:05
now delegating filter proxy will delegate your request to the filter what is that filter that
3:12:11
filter is you already know uh spring security filter chain and this filter is getting created where
3:12:18
anybody remember anybody remember where the filter is getting created it will go to your
3:12:24
config file i told you you have this unannotation right enable spring security now in this enable
3:12:31
spring security you got one class called uh web security configuration click on this
3:12:38
now inside this if you'll go down you'll have one particular bean you can
3:12:43
see this bin don't see the code see the bin see the documentation creates a spring security filter chain
3:12:49
now you can see it will be returning a filter and the filter name is what bname is what click on this default
3:12:56
filter name bring security filter chain now there are two things i told you right uh there are two classes let me
3:13:04
close everything close others there are two classes one is your
3:13:09
security config classes where basically you are creating a spring security filter chain and one is
3:13:15
initializer classes and this this guy is basically your delegating filter proxy now this
3:13:21
class is going to do what it is going to look for a bean that bean is spring security filter
3:13:27
chain okay now delegating filter proxy which is basically getting created by this guy abstract security
3:13:34
web application web application initializer internally this class this delegating filter proxy
3:13:40
is going to register your spring security filter chain that you are creating here
3:13:45
by by using this guy okay so we'll be talking about that later maybe it will make a lot of sense after
3:13:52
that but let's complete this diagram okay this thing makes sense oh no hello oh no
3:13:58
yes yes i am yeah yeah i'll be telling more about this
3:14:03
whatever i'm just telling you can you go back yeah can you go back to
3:14:09
your security configuration file okay
3:14:17
this is the security configuration file yes hello can you guys hear me
3:14:24
sorry sorry sir i didn't really i was on mute okay go down yes i can here
3:14:31
sir where you are using authentication basically http request a little bit more i guess maybe there
3:14:38
you are calling that okay this one yes yes yes
3:14:44
okay so like here we are telling spring to use form login or http basic
3:14:49
for authentication filter if we are going to use face cam thumb or whatever for that
3:14:58
welcome back to that good good observation welcome back to that good question yeah i i will be coming back to that don't
3:15:04
worry yes so you are saying that okay if i want to do a if i want to create another filter that
3:15:10
filter is going to handle uh the otp validation then i need to create one more
3:15:15
just like this right here that's what you are asking yes sir something like if i'm going to
3:15:20
use it i do need to mention sure i have not taught you how to create a
3:15:25
filter yet hold on to it hold on to that question yes but yeah good question i'll
3:15:31
you will be getting your answer uh with this week only okay don't worry so for now let me complete this one so first
3:15:36
the request will hit the authentication filter the authentication filter will convert the http
3:15:42
request object to authentication object now the number three will be what will be happened
3:15:48
after that the authentication filter will send the authentication object to the authentication manager now
3:15:54
authentication manager will execute all the authentication provider and this is the step number four
3:16:00
that authentication manager will again send the authentication object from here to here here to here then here
3:16:06
to here now authentication provider will do what we will be using user detail service
3:16:12
number five and the password encoder internally to authenticate the user okay
3:16:20
now once this is done the authentication object will go back to the
3:16:25
authentication manager if the authentication happens number seven then from here it
3:16:32
will again go back to the authentication filter so number eight
3:16:38
step number eight and after that this particular authentication object will be stored here because if it is a
3:16:45
if if it is a valid authentication this is the number ninth state so what if what if someone
3:16:52
is giving a bad credential then obviously in the user detail service only we are writing right we are throwing exception if you
3:16:57
remember can i go to my user detail service here only we have written some if clause
3:17:04
right username not found exception you remember we have written this piece of code on friday if the user is not found if
3:17:11
the customer is null then we are throwing the username not found exception then here only it will throw an
3:17:17
exception that exception will again internally handled by spring and will be converted to exception object
3:17:23
then someone will get error in the login page that okay the user is not found or bad credential or things like that okay
3:17:30
so this is the complete flow and i'll talk about more about these things tomorrow
3:17:35
okay and we'll keep talking about this architecture from today onwards and let's see how much comfortable will
3:17:41
be by friday okay but this one is making some kind of sense i mean whatever we have discussed
3:17:47
some kind of sense fifty sixty percent seventy percent why seventy percent why not hundred percent at least the theoretically
3:17:54
whatever i told is it making sense so far no yes yes sir
3:18:00
yes sir workflow makes sense glad to hear that but you know code wise we will see okay
3:18:07
very interesting thing guys if you understand this flow no then you know jwt you know whatever
3:18:14
things you will be learning make sure one thing this particular architecture will be same
3:18:20
okay this particular flow will be same okay and you know then we can we can play
3:18:26
with all this all these people i want to break my flow from here here from here only i want to give my own authentication
3:18:32
i will be removing these two things i don't want to use all these things can i can i authenticate here only can i
3:18:38
write instead of dow authentication provider can i write my authentication provider here
3:18:44
maybe i can do i will not change this one imagine maybe tomorrow i'll tell you this let's
3:18:49
say i don't want to that authentication provider is springs implementation class right i'll be using my authentication
3:18:57
my form authentication let's say we are doing form login now so that would be easy form authentication provider
3:19:05
okay i don't want to use that dow authentication provider i will be dropping these two things is
3:19:10
it possible of course yes okay now spring is internally is using uh authentication lagging for me or for
3:19:18
everyone i'm not sure okay is it lagging for everyone no for
3:19:24
me no okay no i'm almost done what i want to say
3:19:29
that so authentication provider is the interface data authentication provider
3:19:34
is the implementation of the authentication provider the spring profiles right now let's say if you don't want to use
3:19:42
that data authentication provider you want to create your own authentication provider called my form authentication provider and you don't
3:19:49
want to use all this stuff right here you want to write your logic here itself is it possible of course yes you can
3:19:56
drop it okay maybe tomorrow we can write one authentication provider just like this and we don't want to use that user
3:20:03
detail service and stuff like that and we will understand more about these things okay
3:20:09
750 already so yeah you can stop the recording right now
3:20:15
[Applause] [Music]
3:20:34
[Applause] [Music]
EP:- 17 Building custom UserDetails / Spring Security flow : the code insight
3:21:00
okay so basically before we get started let's discuss a little about the spring security architecture
3:21:07
okay i know a lot of things we have covered we'll be seeing everything in action if you don't understand anything
3:21:13
that then also i'm good that's that's really good that if you if you haven't understand anything okay
3:21:19
so right now what i want to tell you guys that okay this can can anybody explain me a little by
Spring Security flow : the code insight
3:21:27
looking into the diagram the diagram is just in front of you right now the lip can you try explaining this one
3:21:32
like how the flow goes through whatever you understood so far there is no right or wrong i have not covered anything so far i i
3:21:39
will be going step by step but whatever you know whatever you understood yeah yeah
3:21:46
like suppose if user wants to log in uh so from the client mission uh we are
3:21:51
taking the username and password uh the first the request comes to
3:21:56
delegation proxy filter uh from that it will come to the authentication filter
3:22:03
okay okay and it will create a authentication object perfect and it will falls to the
3:22:10
authentication manager from there it will the flow will go to authentication provider
3:22:16
and from there it uses the user detail service and the respective password encoder perfect and
3:22:23
who is that guy who's that guy authentication provider what is the default authentication provider that
3:22:28
spring provides diao authentication provider it is going to provide perfect so that internally calls this
3:22:36
user detail service uh with the help of password encoder once the user is authenticated then
3:22:44
it will sends back that object to the authentication filter and it will uh authentication manager
3:22:51
from here here yeah authentication manager and from authentication manager to authentication filter
3:22:58
and it will place that uh authentication object in the context holder so from the next time onwards uh any
3:23:05
request which is coming from the same client machine it no need to validate again this process exactly perfect good job
3:23:13
yeah so there is a yes or no question can i have multiple authentication
3:23:19
provider okay uh okay okay hold on hold on don't give the answer
3:23:24
uh oh no can we have multiple authentication provider this guy authentication provider
3:23:31
just i heard my why and my name can you please repeat the question yeah so can can we have multiple
3:23:37
authentication provider yes okay for an example it's a
3:23:44
thumb uh uh authentication provider basic authentication provider uh
3:23:51
basically basically the way you want to authenticate yes to authenticate using otp or if
3:23:58
someone wants to unlock the web application by using his face or by using his thumb
3:24:03
impression or by giving the plane username password things like that we can have multiple
3:24:09
authentication provider so who is the guy who basically calls your authentication provider
3:24:14
basically authentication manager perfect authentication manager this guy is going
3:24:20
to check all the authentication provider that you have maybe you can have several authentication provider maybe i
3:24:26
can just write it uh somewhere maybe i can do what maybe i can create one more slide
3:24:32
okay we'll go with this we'll debug it don't worry so right now ctrl c ctrl v
3:24:39
imagine like let's make it white okay so imagine we can have
3:24:47
um a otp authentication provider
3:24:53
a uh what we call that a face cam or a face let's say
3:25:00
face cam authentication provider okay we can have one more
3:25:07
control c control v let's say we can have authentication providers just like this multiple authentication provider okay
3:25:14
thumb impression authentication provider things like that all these providers will be called
3:25:19
one by one by the authentication manager and the right authentication provider will be executed
3:25:25
okay and that authentication provider logic will be happen if i'll be using if let's say
3:25:31
authentication provide otp authentication provider will be used then maybe the dow authentication
3:25:36
provider will go away the otp authentication provider will be used now think like you know we may have
3:25:42
a different flow for this okay right now we we may not use the default you know user detail service and
3:25:49
password encoder right now maybe we we can we can use something else to authenticate whether the otp is
3:25:55
matching okay the the otp that the user is providing and the otp that we have sent to the user whether that is
3:26:02
matching okay so then the flow will go to here then the flow will go to here then if the authentication successful the
3:26:09
object will be here in the context folder and obviously the response will go back to the client
3:26:14
okay perfect uh so i think this makes sense all right
3:26:21
so now let's do one work can we create our own authentication
3:26:27
provider right now i think we can create one of our own authentication provider and let's see whether the things are working or not
3:26:33
so right now uh can we okay before i go for anything let's
3:26:40
let's do some debugging okay because that's the only thing i don't know if you are comfortable or
3:26:46
uncomfortable if you're uncomfortable with debugging i feel i should give you give you a debugging session to everyone
3:26:52
the people who do need it just like if you i mean you are uncomfortable while debugging you can join that session
3:26:58
maybe on sunday we can have okay one debugging session and the people who are already comfortable with debugging please skip
3:27:05
this session but guys be sure you are you are comfortable with debugging because that's the only thing that you will be doing in your
3:27:11
real time and i hope that everyone is working and you know you guys know the importance of
3:27:16
debugging here so right now if i'll go to where if i'll go to the user detail
3:27:24
service this is the service that we have written right last time customer user data service i am here can
3:27:31
anybody explain me this piece of code what we are basically doing here maybe anyone wants to explain
3:27:39
this piece of code we are over adding load user by username method okay load user by
3:27:45
username method why we are overwriting because we want string to fetch data from you or
3:27:50
our schema basically our schema what is our schema that we have defined yeah it is customer
3:27:57
something like yeah this one customer this one okay now i got my username of the
3:28:03
password obi one two three four five six isn't it let me go back okay they say okay now
3:28:08
can can you please help me understand of the first line 20 line number 28 what we are doing yes
3:28:14
it is our implementation basically in at this method we are fetching customer
3:28:19
data if you control and click on the implementation yes you will be able to see the
3:28:26
method yeah here here we have defined our query okay okay here we have defined
3:28:32
our query and that and line number 23 we are using jdbc template through which
3:28:39
we are fetching data using query for object perfect perfect
3:28:44
actually you know what this is a bad implementation maybe sometime it will pitch you i this will get you error i'll just tell
3:28:50
you when it will be failing this is not good but anyhow this is working right now i'll just tell you a scenario where this
3:28:56
is going to fail but anyhow this is going to give us back a customer object let me go back then then uh josh we are checking if the
3:29:04
customer is equal to difficult to now basically this will never execute okay anyhow if the customer is not there if
3:29:10
we if we are not able to pitch the data right here then we'll be throwing an exception
3:29:16
if we if we have the data right here then we are creating a user details object and we are giving back the user details
3:29:22
right now this will go back to whom now i mean this load user by username who is calling internally
3:29:29
anyone right now user retail service specific is defined
3:29:36
yeah no who is calling this load user by using a method see the diagram authentication exactly
3:29:43
da authentication provider is calling isn't it yes right now the call will come from here
3:29:49
to here right then dio authentication provider only will be using the user data service to paste the
3:29:56
user and once the user will be pasted then the object will be given back to the authentication provider
3:30:02
the authentication provider will give back the object to the manager the manager will give the object to the filter
3:30:07
then the filter will store the object in the context folder isn't it the lip now okay if you are if
3:30:13
you are not aware about this one thing we can do is debugging right why to remember all this thing nobody is
3:30:19
telling you to remember the code okay we don't have to mug up so what we can do
3:30:25
we can do one thing we can stop the server we'll put a breakpoint here i think i already have a breakpoint in line number
3:30:31
28. maybe i'll have one more in line number 47 this is my user detail service customer user data
3:30:38
service impl which is my own user detail service okay so now what i will be doing let's
3:30:46
you know start my application in debug mode
3:30:51
so now we'll see okay we'll see the call stack how the call is coming through let's say i don't know spring security i just want
3:30:58
to understand the flow i know i know nothing then how i'll approach it first of all i
3:31:04
know if i'll go to the login page if i'll try to log in first of all the you know load users by username
3:31:10
method will be called so internally spring security is going to call
3:31:16
this particular method to authenticate the user okay and right now if i'm gonna provide
3:31:23
my username three four five six this is the password
3:31:29
that i have in my database avi is the username of v123456 is the
3:31:35
password now let me go back let me do a login okay now i can do a switch okay now the
3:31:42
flow came here now how the flow came here now you see okay now whatever the flow that we have discussed
3:31:48
so far see see that first the flow came to where username password authentication filter
3:31:56
see here username password authentication filter right now this is the call stack now you
3:32:02
are in this method right my flow stop in this method see here can i
3:32:08
show you okay are you guys able to see this or i need to minimize this one
3:32:14
can you see this one customer user detail service this is my class
3:32:19
now the flow stop at in line number 28 this is the load user by username method
3:32:24
now how what how the what is the call stack how this particular method get called so who should be calling by looking into
3:32:31
that looking into this diagram who should be calling this user digital service dow authentication provider
3:32:37
right go there and see the dow authentication provider see the authentication provider dot
3:32:43
retrieve user click here see here now here only they are calling the load user by
3:32:50
username what is this particular class c dow authentication provider go to the top if you don't believe it
3:32:56
the authentication provider only right so that authentication provider is calling your retrieve user why it is
3:33:02
calling because i told you right we have this guy what is that guy name authentication provider authentication
3:33:09
provider implementation is that authentication provider how many methods we have inside the authentication
3:33:15
provider anybody remember two methods one is authenticate one is supports
3:33:20
right so this retrieve user this retrieve user method should be called
3:33:26
from authenticate method so you can click on this again you can see the authentication provider click on this call stack see here
3:33:33
retrieve user is getting called here now come here you can see this is the authenticate method
3:33:39
right so authenticate method of dow authentication provider is basically calling the retrieve user
3:33:46
method the retrieve user is calling the load user by username and that's why you are getting uh your
3:33:52
flow is coming to here to your class customer detail service import
3:33:57
and this is your load user by username okay clear is i mean that this part is clear see the diagram
3:34:03
authentication provider now authentication provider then it is using user detail service load user by username method to paste
3:34:11
the data from the database okay now i'll just give you a little bit of uh
3:34:16
you know idea about other thing then i'll just show you uh the complete stack you can see first
3:34:22
the flow is going to here username password authentication filter right now delete was explaining
3:34:29
you authentication filter what kind of authentication filter authentication filter is an interface but we have so many implementation
3:34:35
classes right now what is what is the what is the filter which is right now getting used i told
3:34:41
you right whenever someone is trying to log in here by giving the avilage and password just right here whenever
3:34:47
he's doing login we have our filter chain i told you in the very first episode
3:34:52
that filter is which one this guy username password authentication filter
3:34:58
this is the filter which will be used whenever someone is doing a form login and that's how we can see
3:35:04
first flow is coming to username password authentication filter then the flow is going to you can see
3:35:11
provider manager okay who is this provider manager this is basically your this guy authentication manager
3:35:18
implementation this is an interface the implementation of authentication manager is provider manager so provider
3:35:24
manager is calling the authenticate method passing in an authentication object then the provider manager is calling
3:35:31
what the authentication provider see here the provider manager the authentication manager will call the
3:35:37
authentication provider what is the implementation class dow authentication provider see that one is getting called
3:35:42
right now authentication provider again it is called calling the authenticate method by passing in an authentication object
3:35:48
now the dow authentication provider is going to call your you know customer user detail service load
3:35:54
load user by username this one is calling your user detail service okay if you would
3:35:59
have used jdbc user data service then you know the load user by username method of jdbc
3:36:05
that user digital service would have called if you would have used uh you know in-memory user detail service
3:36:10
then load user by username method of in-memory user data service will be called so right now we are using our own
3:36:16
user data service so our user data service load user by username method is getting called
3:36:22
so now see a first filter then manager then provider
3:36:30
then your user digital service making sense guys i mean i'm not going through the course
3:36:36
let's see the call stack here see how that particular method this particular method load user by username
3:36:41
how this method is getting called by the authentication provider how the authentication provider
3:36:46
is getting called by the provider manager how the provider manager is getting called by the you know username password
3:36:54
authentication filter or the authentication filter same diagram authentication filter authentication manager authentication
3:37:00
provider user data service now you can see you can see the authentication object
3:37:05
will be created and will be passed to every layer and that's what you can see every time they are calling they are
3:37:12
passing in the authentication object now you can see uh here they're passing the authentication object here
3:37:18
they're passing authentication object this username password authentication token is authentication object i'm gonna tell you
3:37:23
right now and right now that's how the things are basically working and the flow is passing on
3:37:28
let's not get mad on this let me resume resume regime make it over now let me try to simplify
3:37:34
it okay this is this is making a little bit of sense to you right now just a little bit yes i wanted to ask you one thing i
3:37:42
really don't understand much this debugging thing so we saw many classes
3:37:48
called left right and the flow was uh like uh in a order uh yes but
3:37:55
to talk okay yes so in between also i saw some lines were there what was that like
3:38:02
and basically i don't want to oh i i don't want to drag your attention to those methods because i don't know what it's happening internally right yes
3:38:09
that is happening but i just want to make you understand this flow okay because in interview they'll be asking you this thing so you should be
3:38:16
okay authentication filter manager provider then service then we will be seeing the right now those classes so that you will
3:38:22
be little more comfortable and let me tell you by the time you won't be debugging by yourself
3:38:27
if i'll explain you for three months then you will never be understanding that you have to debug by yourself
3:38:32
okay and uh you just have to see the classes by yourself and see guys if i don't want to understand this that's also fine
3:38:39
but obviously having an understanding of the internal stuff will make you better okay and will make
3:38:46
you feel better and confident okay but before we go for all these things now let's talk about
Developing Custom UserDetails
3:38:52
few other things and let's uh let's see some internal classes okay okay so
3:39:00
right now what i can do i can stop the i can stop my you know debug
3:39:07
i mean uh the server now basically okay before i move to the authentication
3:39:12
provider and before i start explaining you something now we here we are using the user detail
3:39:18
service right and here in the user detail service load user by username method is
3:39:24
returning you a user details object now this user details we know that there is a class called user
3:39:29
that i have told you maybe in the first second or third episode that okay we got a class called
3:39:35
user and using the user class we can basically create the you i mean we can basically build the user
3:39:42
and that's gonna help us to give a user details maybe some time you will have a requirement in your real
3:39:48
time or maybe someone maybe can ask you in your interview that okay can i write my own class like
3:39:56
user right now if you remember this user details is an interface right do control t i told you we got
3:40:03
implementation class of this called user right user details implementation
3:40:09
classes user can i create i don't want to use that user class right here what what i'm using the user
3:40:16
class and i'm doing with username with password and roles and or i can do user user equal to new user
3:40:23
and i can pass in all these three things let's say i don't want to use that user class
3:40:29
can i create my own user class is it possible or not now i don't want to return i don't want
3:40:35
to use this user class i want to create my own user class so how i will be doing it
3:40:42
yes yes yes yes by standing user interface yeah user
3:40:50
class i can directly extend or why should i directly extend their class i can implement implement user details
3:41:00
perfect perfect so let's go let's go ahead and do that maybe we can do this thing that's gonna give you some little more idea then we
3:41:07
can talk about the other classes that we have okay so now what we can do
3:41:12
uh maybe i can go to the dto here only let me create a here only why i should use some eclipse
3:41:19
shortcut instead of using those things let me do one thing
3:41:24
um first of all let me close all this thing let me delete it and maybe i can delete
3:41:32
all these things this is not needed now here instead of returning the user details
3:41:37
i'll create a new class i can just create a class like new my my security
3:41:46
user okay let's say this is going to be my new class obviously i haven't created this class but i can create some one of the
3:41:52
clusters like this and here previously i was i used to pass my username password and role
3:41:58
right and this class responsibility will be build and user object so i will be
3:42:04
giving this inside this constructor i can give what is my okay from this customer i will get
3:42:12
everything right so i'll create a cons constructed inside that class called customer
3:42:17
dot get username comma customer dot get password and comma
3:42:25
customer dot kit what is that row rules
3:42:32
okay now obviously it is going to complain me that okay you don't have any class called my
3:42:37
security user so you don't have any constructor like this so i'll just tell eclipse that go ahead
3:42:42
and create one class for me okay and i'm gonna put it inside the dto
3:42:48
package okay enter so here i got my
3:42:54
my security user class which implements user details so right now this is gonna be
3:42:59
my user class now i can create one constructor inside this maybe i can go there again ctrl s
3:43:06
i can hover on this and i can say create a constructor which is going to take a username
3:43:13
password and a role inside that particular class called my security user hover on that
3:43:19
create a constructor okay i got a constructor here now i will be inside the constructor
3:43:24
i'll be getting my username password and role so i have to save this one maybe i can do what
3:43:30
i can do private um string username private
3:43:37
string password private string
3:43:44
roles it should be a list of roles but obviously i am passing string and you
3:43:49
remember right over you in my database i got only one role called admin so let's go with that i know you guys
3:43:55
understand that we can have multiple roles for a particular individual so right now i'll be getting the username password and
3:44:01
roles through this constructor if you remember if i'll go to this impl here i'll be
3:44:06
sending uh using this constructor i'll be sending username password and rules
3:44:12
so what i will be doing i'll go here if i do control s the error should go from here yeah the
3:44:18
error is gone from here we have two semicolon okay now we are passing username password and roles
3:44:25
let me click on this here we can do here i'll get username so i can set that
3:44:31
username to this so i can say this dot username is equal to whatever i'm
3:44:38
getting this dot password whatever to whatever i am getting
3:44:44
password there you go this dot uh rules okay okay this dot rolls
3:44:52
do whatever i'm getting okay everything is right now set to this value now you know that right inside our user
3:44:59
details we have different method that spring security is going to internally use this method get authorities to get the authorities
3:45:06
that's going to be the rules i told you a third is main roles and obviously it always look for a collection object
3:45:12
of granted authority just like that spring security will use the get password method get user name method uh is the
3:45:19
account is expired if the account is logged if the credential is not expired and if the
3:45:26
user is enabled all these things we have to override so now let me close it i'll go to my security user my own class
3:45:33
so username password roles i have already initialized here so now what i can do i'll go to the
3:45:39
get password so i know the user password right now user user will give the password right
3:45:44
here right now we are calling the my security user and we are giving the password okay that password we are collecting
3:45:50
right here right here we are collecting the password and assigning it to this guy now we can
3:45:55
simply return this guy right this password i'll just give password okay simply username
3:46:03
i can return whatever i'm getting here username i'm setting it to this guy so that username i can return here
3:46:10
okay and whatever i'm getting roles i can i can i'm setting it over here i can return the rules
3:46:16
with the authorities but hold on this is not a simple string i can i cannot just say it rules it is going to give
3:46:23
you exception it's going to give you error because obviously it is needing a collection of granted authority
3:46:29
so you have to create a collection now i have already told you how to do it
3:46:35
maybe couple of times maybe are a list of what is the collection type
3:46:40
granted authority you can only put the object inside this area list which is gonna be a object of granted
3:46:46
authority so granted authority authorities is equal to new
3:46:54
rl list of granted authorities then i can do authorities dot add and here i can put
3:47:03
roles dot what is that roles i cannot put roles here basically
3:47:08
why because this roles is basically a string and this is gonna the article over here
3:47:13
it is going to say okay give me the object of granted authority so i'll create a granted authority object but i told you already this
3:47:20
granted author authority is the interface if you if you don't know the implementation if you are forgetting the
3:47:25
implementation do control t because you'll you will once you complete spring security you'll forget about the implementation class
3:47:32
so simple granted authority is one of the implementation class use this one so maybe i can say simple granted
3:47:39
authority role 1 is equal to new simple granted authority
3:47:45
and here i can give the roles whatever roles i'm getting that role i'll be giving here and this
3:47:51
role to a control click this is the string and where i'm setting it right here this role i'm sending from
3:47:58
there right the roles i'm sending but i pitching is from the customer
3:48:03
what is this customer click here whatever i'm getting from the database and in my database i got one role i told
3:48:09
you that that role is add me so admin will come here right here
3:48:16
i am sending admin and that admin i'm setting it to this guy and right now that admin
3:48:25
right here i'm converting it to simple granted authority now i'm passing this authorities sorry
3:48:31
this roles right now i can add in the authorities list now here i'm adding the object of
3:48:38
simple granted authorities now i can simply return this guy now i am done it should work okay and okay i'm getting
3:48:46
an exception i will not tell you simple core java concept guys and it's a very important interview question
3:48:52
right now we are done in spring security wise there is nothing to understand but one problem white is giving an error
3:48:59
okay i'll ask to someone the leap you can try to answer this if i'll hover on this see the exception
3:49:06
or see the warning and tell me why we need this
3:49:13
the serializable class my security user does not declare a static final serial version uid what is this
3:49:20
guy not sure anyone needed to give
3:49:26
that id serializable id exactly if you remember this user details is
3:49:31
implementing serializable interface and obviously whenever we are working with serializable interface we have to
3:49:37
generate a serial version uid okay so you don't have to do anything actually this is the concept different
3:49:43
concept i don't want to teach you right now you can just hover on this and you can say add serial
3:49:48
our default serial version uid or add a generated serial version uid maybe i can click on this it will create
3:49:54
a serial version uid just like this this is basically used for the serialization and deserialization
3:49:59
purpose um basically to check whether the person of the class topic for a different uh
3:50:05
you know class if you don't know about the serial version uid this is a very important interview question prepare on
3:50:10
that they sometimes ask you okay what is the need of serial version uid so serialization concept just read read
3:50:16
on that or i'll just just ask me on you on my weekend batch i'll just tell you about this guy
3:50:21
okay so now i think we are ready we have returned the password username
3:50:26
and the authorities the roles and basically all these things account expat and everything i'll just
3:50:32
simply make it true account not expired true account is not expired
3:50:38
account is not locked i can also make it true i don't have any logic for this
3:50:44
credential not expired no it is not expired boolean not expired user is enabled or not yes
3:50:51
the user is enabled mac everything true to true so we have right now created
3:50:56
our own user now it will go to user details do a ctrl t here you can see user class
3:51:02
and you will see our user class also see my security user this is our class
3:51:08
right so now if i'll go here i should be ready
3:51:13
see the code it should be look familiar to you now here we have used our security user
3:51:21
class and obviously we have not used the springs user class that they have created which is a
3:51:27
user details implementation right now it needs a user details object so we are creating our
3:51:32
you know user details object and this class is basically implementing to user details so parent p
3:51:38
equal to new child so user details is the parent and this is gonna be the child
3:51:43
okay so use your details details equal to new my security user i can i can write because this is basically
3:51:49
implementing to this guy so far we are good if someone if someone
3:51:54
will write code like this you can understand right this won't make any difference just say
3:52:00
just instead of using framework class i want to create my own security user class own user class i'm creating
3:52:06
making sense guys i need yes a no
3:52:13
yes okay okay guys are good
3:52:21
yeah sir i got it raju you're fine with this yes perfect
3:52:27
karthik you should be good don't tell me no yeah yes okay cool so right now
3:52:34
just test let's test it only one time then we can proceed what is the time 720 i just want to tell
3:52:39
you some important things uh okay because we have three or four
3:52:45
days after that we'll be starting a new module right so we don't i just i don't want to talk about these things you know i don't want
3:52:51
to pull these things you learned right now enough of security rest of the things we can discuss later
3:52:59
but this week three days more so we need to complete
3:53:04
so did i start it in debug more i don't need debugging i can skip the breakpoints
3:53:10
i can write a b and ob123456 that's my
3:53:16
password do a login oh let's just log in maybe this is previously there
3:53:22
enter it okay let me try to write this obi
3:53:27
v123456 enter there you go i'm logged in right and
3:53:32
basically you can write here that home and there you go
3:53:37
iovi enroll assign this admin and if you want you can do a logout same flow i haven't changed anything but
3:53:44
the implementation class that you have written on last friday i have just changed it a
3:53:50
little i just tweaked it by giving the implementation of my own user okay
3:53:55
hopefully it's making sense right now before we okay we will do some funny
3:54:01
thing maybe tomorrow tomorrow what i will do you know guys we will not use this guy uh user data
3:54:08
service password encoder data authentication provider this dow authentication provider this guy only
3:54:13
a data authentication provider is only you know calling the user data service what about if i don't want to use this
3:54:20
provider i want to use my own provider then i can also do that right so if i'll be
3:54:26
writing my own provider i don't want to use all this thing i want to write all all of my logic in this layer only okay
3:54:32
so to do that before that i just want to tell you a few things so the first thing is we got a
3:54:39
now let me close everything hopefully all these things are clear let me to close others okay
3:54:46
now the next 20 minutes let's see some framework classes the first thing i told that we have a
3:54:53
class here called authentication provider okay now authentication
3:55:01
provider is an interface and in this interface right now we got two methods one is called authenticate
3:55:07
method and one is called supports method okay so first of all let me do one work guys
3:55:13
you know just to make things easy for us i just want to create one more slide
3:55:19
here just like this maybe i can give you all these things maybe once the things are over maybe you can go ahead and just look
3:55:25
into these things and everything will be clear so we got something called authentication provider copy this class
3:55:31
sorry interface this is an interface that we have authentication provider this is having
3:55:38
this is an interface and um okay in this authentication provider how many
3:55:44
methods we have two important methods one is called authenticate method i told you this is used for authentic i mean we'll be
3:55:50
writing our authentication logic just right here so maybe i can just copy this authenticate method
3:55:56
copy this method can i copy this maybe uh till this ctrl c come here ctrl v
3:56:02
okay this is one method that we have in the authentication provider and one more method we have is the
3:56:08
supports method anybody remember what what is the support method work
3:56:13
anyone why why do we need the supports method inside the authentication provider yes i
3:56:19
told you right if if someone is trying to do authentication let's say someone is trying to do a
3:56:25
uh you know authentication by providing his otp then whether this uh i mean we may have so many
3:56:31
authentication providers i told you know fastcam authentication provider thumb impression authentication provider
3:56:36
maybe 10 different other authentication provider but whether that authentication provider supports
3:56:42
okay let's say the user is trying to use uh the thumb impression okay by using the term
3:56:48
impression only he is trying to log in okay but whether the all the authentication provider that we have
3:56:54
the authentication manager will go for all the authentication provider one by one maybe
3:57:00
passcam thumb impression otp authentication provider maybe just
3:57:05
imagine like we have many authentication providers right here now the authentication manager how it
3:57:11
will know that which particular provider to use by using the supports method okay so
3:57:16
authentication manager will check okay this guy is trying to login through a form so basically for that uh you know the
3:57:23
form authentication provider maybe let's say i'll have another authentication provider maybe a form
3:57:28
authentication provider let's say someone is trying to log in through a form now this authentication
3:57:33
manager will check okay all the authentication provider it will execute one by one but whenever it
3:57:39
will find okay form authentication provider okay that's going to support this is the supported authentication
3:57:45
by i mean then only it is going to track that okay this is the authentication provider that i
3:57:50
need to use how by using this supports method let's say someone is trying to use through the face okay now this
3:57:57
authentication manager will execute all the authentication provider it will check the supports method of
3:58:02
this okay whether form authentication provider is supported no whether the facecam authentication provider is supported
3:58:08
now the supports method this method will say okay yes that's the authentication provider
3:58:14
that you need then what will happen this particular authentication provider will be used so that's why
3:58:19
we got two methods authenticate method where we'll be writing the logic supports method which is going to check
3:58:25
that whether it is a valid authentication provider or not now the default uh authentication provider that we have here
3:58:32
if i'll go here ctrl t on this the default one that we are using is the
3:58:38
authentication provider let me copy the name of this let me go back there and let me
3:58:44
paste it and this is going to be our class name okay so this is what we have
3:58:50
and obviously you know these two methods should have been overridden here and the actual logic is here okay okay
3:58:56
so now authentication provide authenticate method is taking an authentication object
3:59:02
i'll be coming back to this authentication object but before that one more guy we have spoke right what is that one authentication
3:59:10
manager let's go to that method authentication
3:59:15
manager this is an interface coming from work does spring framework the security authentication so right now
3:59:23
in the authentication manager is another interface and we have only authenticate method
3:59:28
here okay the same authenticate method we have here okay so in the authentication manager is again interface
3:59:34
maybe i can copy the same slide ctrl c ctrl v now this is gonna be authentication
3:59:41
manager let me copy this authentication manager is another interface paste it here okay now the
3:59:48
authentication manager does have only authenticate method okay and basically now authentication manager
3:59:55
got a implementation class what is that implementation class do a control t
4:00:00
you can see there are there are a few classes but the one that we will be using is the provider manager okay if we'll go
4:00:06
to the provider manager you can see its implements the authentication manager and if you will do a control
4:00:11
o look for authenticate see we got authenticate method right and you see i will tell you
4:00:16
tomorrow there is a for loop right and this for loop will do you know what get providers it is going to get all the
4:00:23
providers and will check one by one whether that is the right provider whether that is the right provider
4:00:28
okay you can see provider dot authenticate so basically i told you this one no if you seen the this one authentication
4:00:35
manager will call the authentication provider one by one so it will run a loop
4:00:40
here and it will keep calling the supports method of this one this one this one this one and it is
4:00:46
going to keep iterating here here here here till it's find a match if it doesn't find a match it'll throw
4:00:52
an exception so how the authentication manager will loop over all these things because it is an interface we have implementation
4:00:59
class for authentication manager what is that implementation class this guy okay i didn't remember anything i see i
4:01:06
just opened the authentication manager class i did a control t okay this is the provider manager click here
4:01:12
i don't have to understand i don't have to learn things if i know how to open files i i will be understanding right so do ctrl
4:01:19
c and go there maybe this is the implementation class there you go everything you
4:01:26
remember two things we remember so far authentication provider now authentication provider is the
4:01:32
default implementation then another one we have authentication manager provider manager is the default implementation
4:01:37
i'll just tell you one last thing okay that guy is now if you see if you go to
4:01:44
i just told you now right here for when i was explaining the flow to you
4:01:49
i told you first of all when the flow will come to here to the authentication filter
4:01:54
the authentication field here i told you yesterday every kind of request which is coming to
4:02:00
our server is the http request now that request is getting converted to authentication object
4:02:07
now that authentication object will be passed to here then authentication manager will pass that authentication object objective
4:02:13
here then that object will be passed to here then again you know the authentication manager will be keep
4:02:19
authentication object will be keep moving and once authenticated it will be stored here now what is that
4:02:24
authentication object now i'll close all these things
4:02:30
go to authentication manager
4:02:35
this is the authentication manager we got one class one you know method here called authenticate it is taking an
4:02:42
authentication object but authentication is not a class click here
4:02:47
you see this is not a class this is an interface okay and you know what you know about
4:02:54
user details right you have if you remember control safety user details okay if you know about this
4:03:02
guy the authentication object is just directly i mean just similar to that see in the
4:03:09
user details you have get authorities method so that you can get the authorities of the user get password to get the
4:03:15
password of the user get username to get the username of the user is the username account is expired
4:03:21
things like that right now close that now if you go to the authentication object see here now you have get
4:03:27
authorities i'm i'm right now not in the user details class i'm in the authentication
4:03:33
you know interface and this is just a copy paste of user details now you may ask me like okay why do we have a
4:03:39
similar interfaces just like this i'll just tell you right now you can see get authorities method is here
4:03:44
get credential is here create credence element it will give you the password get details okay and you'll have get
4:03:51
principal you know already principal means user this is going to give you the username and uh basically you know is
4:03:58
authenticated whether the user is authenticated similar methods we have here so just like the user details
4:04:04
we have another class just like authentication why do we have why do we have another class because
4:04:09
spring security people want to create i mean authentication i mean a class or interface for authentication
4:04:15
in each layer in this layer they have given us the authentication interface in this layer they have given
4:04:22
us the user details interface now they don't want to tightly couple things they don't want to create
4:04:27
one object for every layer so this is the service layer this is kind of a service layer right okay this
4:04:32
is kind of a different layer for this they have created the authentication object so okay so right now we know that
4:04:38
the authentication is basically an interface by using this interface we can we can see the authentication details of an
4:04:45
user whenever you are doing a username equal to something password equal to something whenever you will do a login
4:04:52
username password everything will be there inside the authentication object why i told you when the request comes
4:04:59
here the authentication filter will convert your http request to the authentication object now
4:05:06
whatever the data you are filling in here username password everything will be there inside this object
4:05:11
and how you will retrieve those things by using these methods okay if you want to retrieve the
4:05:17
authorities or the role of the user using the get authorities method i want to get the password of the user whatever
4:05:22
he entered just use the get credential method and if you want to have the username
4:05:28
just use the get prince power get principal if you remember right in the inside the get principle
4:05:33
basically this authentication is exchanged to principal and if you go to principal it got a
4:05:39
get name method which is going to return you a string and you can see return the name of the principal see the documentation
4:05:44
this is basically give you the name of the user principal menu okay so similar class we have
4:05:50
authentication now one last thing okay this is the last thing after this i don't want to tell
4:05:56
you any other classes or interface this is the last so basically we got authentication class right
4:06:02
authentication interface right now it has various method can i copy based on methods so that next time you'll understand it better
4:06:09
get authorities copy that come back let's paste it here
4:06:17
ctrl v okay get authority now another method we have is get credential
4:06:23
let's say ctrl c ctrl b authentication has get credential to get the password of the user ctrl c
4:06:30
and paste it here ctrl v maybe we'll we can write one more method get authorities what is that get
4:06:36
principal okay get principle will basically give us the username ctrl c
4:06:41
go there ctrl b just like that we have many methods inside the authentication which is going to give me the i mean
4:06:47
authentication details the user is trying to log in okay what is the implementation class
4:06:53
now this is the only thing you have to remember we will be using that class tomorrow do a control t no need to ask me do a control t you can
4:06:59
see these are the abstract class one class we have that's called username password authentication token
4:07:06
this is basically the authentication object whenever whenever i think dilip was explaining
4:07:11
whenever he is saying sorry whenever he is saying once the http request
4:07:18
will be converted to authentication object by the authentication filter but hold on authentication is an
4:07:24
interface right how it will be converting it to an object because we have implementation class
4:07:29
what is this object this guy ctrl t go to here username password
4:07:36
authentication token this guy is basically the implementation of your
4:07:42
authentication interface control see this and ctrl v it right there i don't want to
4:07:48
tell you anything this is enough only it will take you three times reading
4:07:53
to i mean get acquainted with this class and don't worry we'll be learn we'll be again we have
4:07:59
four more days okay we'll be talking about these things a lot and you will be understanding everything about it so all these things should have
4:08:06
given the implementation by this guy so now you can understand the authentication object
4:08:12
will be converted to the authentication token okay now we'll do a final debugging
4:08:18
before we wrap up maybe 10 minutes more can i take or you guys are bored okay
4:08:27
everyone's silent why yes okay hey are you guys okay with all these
4:08:33
things i know a little bit of theory that we never discussed are you you are
4:08:38
okay with all these things bunch of classes new classes the lip you are okay yeah yes yes
4:08:48
okay right you fine fine a brush okay perfect so
4:08:54
the last thing we'll do now just a recap authentication provider implementation
4:09:00
is that authentication provider next one authentication manager implementation is provider manager
4:09:07
next one authentication implementation is username password authentication token
4:09:12
okay so now let's see the diagram again let's do a final debugging and
4:09:18
everything will take up tomorrow and i'll just encourage you to do the same debugging today okay
4:09:23
so you don't have to do whenever i say debugging you don't have to do magic just put a breakpoint and start
4:09:30
debugging you will you will understand everything if you don't understanding ping me i'll help you right so close others this is a good
4:09:37
time guys maybe once we move to spring rest everything will be easy again so you'll be feeling like okay these are very
4:09:43
simple thing okay i can do it i know you can do all the simple thing but these are the things that you need to take care
4:09:48
okay people will skip this thing but you don't skip this okay you just go with all these things
4:09:54
now let me do a close others maybe i'll just go to my user
4:10:01
details what is that user details service the one that i have written is which one
4:10:09
let me do a star which one i have written customer or
4:10:15
something i have written customer user data service i let me activate all the breakpoints i
4:10:21
got two breakpoints here in the line number 25 and 32. now let me see the flow you'll understand we'll compare this with this
4:10:27
guy so now let me start the debugging let debugging is already
4:10:34
started okay let me go to the login form first of all let me hit that slash
4:10:39
request it will take me to the login form now i'll give ob and
4:10:45
ob one two three four five six enter okay now i'll switch the
4:10:51
perceptive and i'll see how the flow is coming okay right now my flow is here
4:10:56
in the user detail service of my own it is calling the load user by username okay now first the flow should come to
4:11:04
where first the flow should come to see the diagram the flow whenever we are hitting it it should
4:11:09
come to authentication filter right now which authentication filter is getting used username password
4:11:15
authentication filter because we are doing a form login now you see user name password authentication filter click here
4:11:22
okay now it will take you to that method you can see right now it should
4:11:28
okay we are in the right method so you you know right uh one thing before we go for that you know
4:11:34
the username password authentication filter will send the authentication object to the
4:11:40
authentication manager right now you can come here uh you can click on the first one
4:11:46
so see this um see this line of code let me do okay this will be pretty much understandable
4:11:52
no need to watch every code no need to look every code so see this one this dot get
4:11:57
authentication manager dot authenticate now it is providing you an auth request
4:12:03
what is this auth request i told you right this one will send an authentication object okay
4:12:09
right now authentication filter which is your username password authentication filter
4:12:14
is calling the authentication manager by giving a authentication object now just see here
4:12:21
uh it is calling the authentication manager who is calling username password authentication filter by passing in a authentication auth
4:12:28
request what is this author request click here see that username password authentication token who is this guy
4:12:34
i told you no click here a username password authentication token is extending to abstract authentication
4:12:41
token click here this is basically implementing the authentication token so who is that guy username password authentication token this is
4:12:48
the authentication object right now the authentication filter let me close everything
4:12:54
now the authentication filter i'm inside the authentication filter this is calling the authentication
4:13:00
manager authenticate method because if i go back to here now the filter will calling the authentication
4:13:06
manager and authentication manager which one is that authentication manager this guy we have authenticate method and
4:13:13
we have to pass the authentication object so what is the implementation of that authentication object which is username
4:13:18
password authentication token so it is creating a username password authentication token
4:13:24
okay with which they are naming as auth request and calling the manager one okay now one thing also i
4:13:31
have told you right when the request first will hit this filter okay once the request will first someone
4:13:38
is going to give the username password first the request will hit this filter now this filter will convert the request
4:13:46
the http request to authentication what where is that happening i didn't tell you like you know i mean i
4:13:53
am not blocking this you can see here now this authentic this is my filter right username password
4:13:59
authentication filter now see what it is accepting request which request servlet request and
4:14:06
servlet response now you see here now you can see
4:14:12
the authentication token they are generating by passing in a username and a password
4:14:18
what is this username and password see here username and password that fetching from
4:14:24
obtain username obtain password from how they are obtaining by passing the request what is this
4:14:30
request this request is http servlet request and that's what i'm saying now see this
4:14:35
request they are passing here they have created a method called obtain username do a control click here now you will see
4:14:41
that here they are doing what request dot get parameter username parameter that will give them the
4:14:47
username right now this should be this should be a little more comfortable to you right now
4:14:52
you should be understanding that now this from this request they are fetching the username and
4:14:58
password and basically username and password they are fetching it from this request and now they are creating a
4:15:05
authentication token username password authentication token which is my authentication
4:15:10
interface implementation this is basically authentication object they are creating by passing in the username and password
4:15:17
and that authentication token they are sending it to here to the authenticate method they are calling the authentication manager
4:15:23
authenticate method they are calling by passing in the authentication token which is the authentication object this guy now they are converting
4:15:32
it to authentication once that authentication is uh over now this guy is calling the authentication
4:15:37
manager the authenticate method we know there is authenticate manager authenticate method here
4:15:42
now they're called giving the authentication object and calling this one now the authentication manager will call
4:15:48
the authentication provider now authentication manager is a interface i told you now
4:15:54
see authentication manager is the interface which is the implementation class provider manager so inside the authentication manager we
4:16:00
got the authenticate method so provider manager is also going to have one more authenticate method
4:16:06
what is the role of the authentication manager see here authentication manager authentication
4:16:11
manager is going to uh you know and all these things one by one and
4:16:16
it is going to run a loop and it is going to find okay whether this one is supporting whether this one is supporting whether this one
4:16:22
is supporting right now what we are using what what is the authentication object the authentication object is username
4:16:28
password authentication token that's basically for home based login now
4:16:33
we already know right if we see this one for form best login we already have dow authentication provider
4:16:39
which is the authentication provider object now authentication manager the authentication manager
4:16:44
implementation is provider manager should call the dow authentication provider authenticate method
4:16:49
by passing in this object now go there now you can see in the call stack
4:16:54
provide now it is now this guy is calling provider manager dot authenticate click here now you will be coming to that
4:17:01
method okay now this one they are calling the hiring the authenticate method here you can go to the top i don't want to show
4:17:06
you that method now see here we have the authenticate method right inside which class provider manager see
4:17:13
here who called the provider manager a provider manager called by filter right see here
4:17:19
provider manager this guy will be called by filter now this guy will be called by manager
4:17:26
right now you can see right now i'm in the authenticate method of the provider manager
4:17:31
now my manager is going to call the authenticate method now which authenticate method this
4:17:37
authenticate method if you do a control click can i do a control click i can see which is the authenticate uh
4:17:43
okay this authenticate method of the provider what is this provider see this provider is authentication
4:17:48
provider now you see it is running a for loop okay don't see the other code it is running a full loop of authentication
4:17:55
provider okay i i have this many providers what is this providers if you click here
4:18:00
this is going to return you a list of authentication provider okay now you see here a list of
4:18:06
authentication provider one two three four five okay it is going to run everything one by one this guy
4:18:11
and it is going to pick a particular authentication provider now go there now it is if i'll go to the
4:18:17
authenticate method ctrl o authenticate here i was previously now it is going to
4:18:23
go for get providers from all the providers it will loop over all providers one by one right now we
4:18:28
have only one if we'll hover over here you can see we should have only one provider here
4:18:34
what is that provider tau authentication provider what is that provider can i hover over here and he can say now authentication
4:18:40
provider so in inside that list right now if i see if i see the get providers it
4:18:46
is having a list of providers i think we should have only one see uh arraylist object if you open this one see only that
4:18:52
authentication provider is there because default implementation only one provider will be there by default spring has only one provider
4:19:00
right the authentication provider right so now let me go to the authenticate method again
4:19:05
now see here now it is going to call the provider's authenticate method now authentication manager is going to
4:19:13
call the authentication provider and it will pass in the authenticate object now see here provider
4:19:18
is calling the authentication method the manager where inside the provider manager is calling the authenticate
4:19:24
method by passing in the authentication object again now you see here authentication object
4:19:30
it is passing now the flow is going to dao authentication provider uh you know if you click here it will go
4:19:36
to go to the retrieve user method now we are inside the authenticate now the retrieve user is basically if
4:19:41
you click here the retrieve user is called the load user by username the load user by username again it will go to the
4:19:48
whatever the class that we have written now it will face the data from the database and then it will try to authenticate if
4:19:53
it is authenticate this object we will be back to here
4:19:59
back to here and will be stored here region region region done right this is where right now it
4:20:06
will not work because it's already timed out maybe i can give again
4:20:12
uh go back to here and just write a b i'll be one two three
4:20:19
four five six enter there you go i'm logged in right home and there you go
4:20:26
you are logout i'm locked out guys making sense yes no
4:20:33
okay i think this is the toughest the toughest session maybe we i have given you a lot of code
4:20:40
work through so tell me right now this is what i want to cover tell me are you are you comfortable with this
4:20:46
with that diagram raju yes sir blush okay yeah just go through go through the
4:20:52
code core please one time just debug it okay the complete flow the lift making sense that's a blush
4:21:00
please debug it oh no kind of okay got the concept
4:21:06
i will lash you have explained many times so yeah you put so many but yes so yes you made
4:21:12
it easy it was not easy let me tell you okay but the flow is right now making sense no no yes but yes
4:21:19
oh no just try to debug okay anywhere you are getting stuck i'll just help you just bring me ping me
4:21:25
in the morning time of tomorrow i'll just debug that with uh once with you if you are not feeling comfortable
4:21:30
okay no no i am very much comfortable oh [Music]
4:21:37
but yeah how you have what you have done i'm very much comfortable okay please do that by yourself or no okay i know the
4:21:43
concept right you should have got it super it should not make a lot of sense to you isn't it today's session
4:21:50
yes sir okay everything is new to me okay and just keep following
4:21:56
your weather explanation okay okay i understand but you just
4:22:02
start from the wherever you are with that security recordings let's go with those things yeah yeah yeah yeah all right cool yes
4:22:09
okay sure sure okay all right
4:22:15
you're good no questions
4:22:28
your voice is a little low today ravi
4:22:34
the flow wise you are okay the debugging is only causing the problem isn't it yes yes i don't know how to do it
4:22:41
let's let's have a debug session otherwise okay but the flow is okay
4:22:48
okay okay once you know debugging that would be pretty much easy yes you should be good yeah
4:22:55
okay all right so okay let's talk about let's do it two or three three times
4:23:00
i'll just give you opportunity to do everything and then you should be feel more comfortable with all these things
4:23:06
i'm sure okay so we'll talk about three four times five times then it will be
4:23:11
printed on your brain i'll just tell you guys to debug one or two times in front of me then you'll be okay with this
4:23:17
are you you're okay with this yes one question with us do we need to create a new class
4:23:24
to implement user details why not to implement users from our entity or
4:23:30
in this example is a customer without creating a new one okay the security user one you are
4:23:35
talking about yes user details what is that customer your
4:23:42
digital service isn't it that's the one you're talking about right yes this guy implementing uh
4:23:49
users from the customer class from the uh from our customer class without creating a new
4:23:55
class yeah we can we can do that we can do that i will but only the thing
4:24:00
is that i just want to show you that this is another approach to do it maybe someone will ask you to do it
4:24:06
okay but yeah of course yes you know you can use the existing classes that we have you know
4:24:23
[Music]
4:24:36
so [Music]
Ep - 18 : Spring Security : Building Custom Filters
4:25:04
so let me deploy my application yesterday we are learning about
4:25:09
authentication provider authentication manager and the stock
4:25:15
and i'll just tell someone else to repeat the flow till my server gets started who's gonna
4:25:21
i mean who's gonna repeat it i mean the flow who's gonna explain that for me maybe
4:25:27
okay the leaf has tried yesterday okay raju you want to try the flow
4:25:34
see the diagram and you can keep explaining yeah whenever the request comes from the client side
4:25:40
http request the authentication filter will
4:25:47
just create an authentication object perfect
4:25:54
then it will then it will go to the authentication manager
4:25:59
with the help of authentication like provider manager yes yes perfect because provider
4:26:05
manager is the implementation of authentication in implementation class of authentication manager
4:26:11
it will search the different authentication providers yes yes
4:26:19
and then what the match found when they match phone you do this
4:26:24
like user detail services implementation class like user details or
4:26:31
password encoder password encoder and two and it will authenticate this particular object authentication
4:26:38
yeah yeah then it will move to there it will move to the authentication manager
4:26:44
then it will store in the context folder context and basically this one is security context folder guys
4:26:51
i missed it security context folder remember this name perfect good job okay so now this is
4:26:57
what we have studied yesterday okay this question is someone for someone else rajiv you can mute
4:27:03
uh this is for um okay the lip for you can you please explain this
4:27:09
authentication provider a little by looking into this diagrams what are this you uh otp otp authentication
4:27:16
provider or what i have explained with this particular diagram by looking into this diagram this basically explains
4:27:22
about the authentication provider can you please give a little bit of hint like okay what authentication provider
4:27:27
is yeah blush like we have different kinds of authentications like suppose if user
4:27:33
wants to log into the particular application using otp form-based authentication
4:27:40
he can do rl some thumb impression authentication he can do or else by face
4:27:46
recognition he can do so depending upon the user's
4:27:51
input we will be having different kind of uh implementation for the authentication
4:27:56
providers so it is our duty uh to implement all those
4:28:01
uh required authentication process perfect perfect okay now is the question
4:28:09
for yash now the leaf said we will have a different uh numbers of authentication
4:28:15
provider so who is the guy who is going to loop over all the authentication provider
4:28:21
and will find the perfect match by looking into the authentication that the user is using like otp or
4:28:27
username password or thumb or by facecam whatever who is that guy yash sir
4:28:33
authentication manager yes authentication manager how many methods we have in the authentication
4:28:38
manager yes only one authenticate method right
4:28:45
and uh basically we have one we have one okay authentication manager implementation is provider manager
4:28:52
and provider manager is basically the guy who who basically checks for different authentication provider
4:28:58
available okay okay now the next question if you talk about the authentication provider and if you talk about the
4:29:05
authentication manager you can say authentication provider it has dow authentication provider is the default implementation
4:29:12
and we have authentication manager provider manager is the default implementation now if you talk about the manager and
4:29:18
provider manager has authenticate method and also provider has authenticate method but provider has one method extra
4:29:25
what is that supports method exactly supports method what is the workup
4:29:30
supports method the lift just it has to support any of the
4:29:35
authentication like form based authentication or face recognition authentication it
4:29:40
should match us exactly exactly so okay next question
4:29:46
um what is the diff okay we got an authentication object can anybody tell
4:29:51
me a little about authentication object anyone authentication object what is that okay
4:29:58
what kind of methods we have already i have written the methods that we have basically by looking into this authentication
4:30:03
you can some i think right now only raj was explaining like whenever a request comes first that uh http
4:30:10
request will be converted to the authentication object right so authentication is an interface i told you yesterday
4:30:16
we got a implementation class of authentication called username password authentication
4:30:22
token this is basically the actual class okay of authentication interface
4:30:28
and we got various methods right here like authorities credential and principal
4:30:33
authorities to get what kind of authorities that particular user has credentials are basically you know the
4:30:39
user password and principal is basically the username just like that so many methods are there
4:30:44
in authentication interface this is just a you know similar kind of uh
4:30:49
interface that we have just like user details right and for user details we got a
4:30:55
implementation class provided by spring called user and for authentication we got an implementation
4:31:00
class provided here called username password authentication token so whenever you you guys say
4:31:07
that uh http request is getting converted to authentication object basically that object is username
4:31:13
password authentication token okay now username username password authentication token
4:31:19
is basically used for form best login whenever someone is giving user name and password as a form input
4:31:26
if someone is giving otp at the time you may need your own authentication type like uh
4:31:32
otp authentication token maybe you can create face cam authentication token a thomas person authentication token
4:31:38
but the default implementation provider is username password authentication token
4:31:43
this one is making sense guys yes yes yes sir okay so
4:31:49
right now okay repti what is the default filter which is getting used
4:31:55
when a username and password is getting submitted as a form for the form based input what
4:32:00
is the default filter we have inside the spring ticket username password filter we have
4:32:07
perform based perform best login we got this filter called username
4:32:12
password authentication filter okay perfect so as of now i didn't
4:32:18
discuss much about filters i'm gonna come back to that tomorrow we'll be creating our own filters
4:32:23
but username password authentication filter is the one which is responsible to uh i mean whenever we'll be giving
4:32:30
our username password login the this is the filter which will be getting used
4:32:35
that's how log out filter whenever we are clicking on logout so basically the spring security filter
4:32:41
chain needs to i mean whenever a lockout request will come let's say someone is logging in okay
4:32:48
let's say someone is trying to go to my home page someone is clicking on log out then this
4:32:55
filter job is it is going to invalidate the sas on the cookies okay it is going
4:33:01
to remove everything from the cache memory okay so those kind of stuff this guy
4:33:06
will be doing this guy will be doing csrf filter i told you this is a cross site request for jerry filter
4:33:13
maybe i'll i'm going to talk more about this um in the coming sessions but csrf is the
4:33:18
is for the protection okay uh this is in in simple word when you are trying to
4:33:24
post something basically posting whenever you are posting data just like um
4:33:29
you know here is this is a login form whenever you are giving username password whenever you are doing a login
4:33:34
what is the kind of kind of request it is get request or post request see there go to source go to main go to web go to
4:33:42
webnf go to view go to that login dot jsp so this is a get request
4:33:47
post request post request whenever you are posting something to the server at that time only csrf will come into
4:33:54
the picture to protect you to to check that whether that post is happening by you or someone else
4:34:00
okay maybe you know you'll go to my website and you click somewhere if i have a
4:34:06
forgery site you know i can post i mean i can retrieve the session from your cookies and i can do a
4:34:13
post to the server let's say to your bank server but if i'll be doing that post
4:34:19
now you can basically post that request but you cannot get the csrf token right the token basically which is
4:34:25
getting generated by the server i'm going to talk about that you know pretty soon but right now if i
4:34:31
will be opening one of the browser if i will be going to
4:34:38
my url control c and let's say if i'm opening the login
4:34:44
page enter and right click inspect element or view page source
4:34:49
you'll be seeing that csrf token here see csrf token you got right because
4:34:55
right now i whenever i'll be posting it this token will go with my session also
4:35:01
so my session will be there i will i should have a station if i'll go to storage if i'll go to cookie
4:35:06
i got a json id already okay and this session is verified already but hold on that is the extra bit of
4:35:12
protection here because i'm gonna post the request okay so posting means i could have pushed my
4:35:17
ik i could have trying to i mean transfer some balance let's say this is my amount this is my
4:35:24
you know person to whom i'm gonna transfer and i'm gonna do submit this is gonna be a post request so if someone is tempering with my
4:35:31
session id okay you can tamper with that but from where you will be getting this guy that you know if i'll go to the source
4:35:38
from where you'll be getting this token right so for every post request this particular csrf will
4:35:45
come to the picture for an extra bit of protection and we are going to talk about that later okay just like
4:35:51
that we have security context persistence filter you guys you guys know about this filter i
4:35:57
didn't explain about this but you guys know about it you know what um i think someone was telling i think
4:36:03
raju was telling right now this particular object is gonna be your authentication object
4:36:08
now this is gonna transfer to various layer and once this particular object is authenticated successfully
4:36:15
it is gonna be there inside the security context holder so next time when a request comes it doesn't need to go through all this
4:36:21
verification process again but we already have the token our authentication object this is basically
4:36:27
that authentication object what is the authentication implementation anyone remember the class name authentication implementation class
4:36:34
name anybody remember the username password authentication perfect
4:36:39
that object is this one so right now if this object is already there inside the holder
4:36:45
then of course yes and then basically this object uh will be basically an authenticated
4:36:52
object and no need to go through the authentication the security persistence holder will give that so who is gonna check okay who's gonna
4:36:59
check uh basically this is a i mean this particular object is there or not this guy
4:37:05
see this is the second filter in your chain so your request so whenever someone is going to log in
4:37:10
you know um there is a request object and there is a response object which gets generated http request http servlet request and
4:37:17
http servlet response and those requests will go through all of these filters isn't it
4:37:22
and all these filters that particular request will go through now when the request will first come to here it will check okay
4:37:29
then already that object is there that um you know that inside the security context folder
4:37:34
already the authentication object is there then i don't need to basically you know authenticate that particular things
4:37:40
again it will pick up that object from here making sense and no need to
4:37:46
no need to go to this one this particular filter will check okay the authentication is already done right now
4:37:52
so i don't have to again transfer that particular object to various layer and i don't need to perform the
4:37:57
authentication again though basically this particular flow is you know for you know for this guy for username
4:38:04
password authentication filter or for you know basic authentication filter these filters are responsible
4:38:10
to authenticate your you know to authenticate the user but there are they're also filtered log
4:38:16
out filter this is not going to help you to authenticate this is going to help you to you know remove the session from the
4:38:22
session and the cookies from the memory from the cache from the system okay and max the user logged out from
4:38:28
the system so this role is different this this particular one will help you to protect you from the forgery
4:38:34
this particular filter security context persistence filter will check whether the whether the authentication
4:38:40
object is already there inside the security holder security context holder if there it is then no need to authenticate again
4:38:46
already the authentication will authentication object will be returned to the next filter okay so like that all these filters does
4:38:53
have a order and we have so many filters here and we can also create you know our own filter
4:39:00
and we can attach it to this particular filter chain we can also create our own filter and and can tag it inside this filter chain
4:39:08
okay and we'll be seeing that how we are going to do it also you can see there is something called exception translate filter
4:39:15
internally whatever the exceptions are getting generated those exceptions are getting handled by
4:39:21
this filter exception translation filter okay so basically when something some
4:39:26
wrong exception is happening we are getting a sweet message just right here
4:39:33
okay process login sorry maybe i can you know oh i'm already logged in
4:39:43
let's say right now uh basically i'm gonna try to give this and this as username
4:39:49
and password whenever i'll do a login internally i have a class
4:39:54
called user detail service where is that class uh controller config service this is my
4:40:01
usual service remember if the customer is equal to null i'm gonna throw a username not found
4:40:07
exception okay i'm gonna throw an exception but it will not give an exception to the end user internally
4:40:13
that particular exception will be handled and whenever i'll be doing a submit see i'm getting invalid login or password
4:40:20
okay who is giving this one who is converting that exception to a user friendly message here
4:40:26
this guy exception translator filter i'm going to talk about this don't worry about it so just like that you know
4:40:32
there are different uh you know filters here and all the filters have different kinds of role if i want to
4:40:39
insert a filter between this filter and this filter if i want to insert a filter before header writer
4:40:45
filter i can insert it if i want to insert a filter after header writer filter i can insert it okay so yeah filter is
4:40:53
just like that this is just some theory and we are going to talk about that maybe uh probably in the next class so
4:41:00
as of now we are on the same page yes yes okay are you guys hearing some background noise from my end the
4:41:06
motorbike sound yes no no sorry
4:41:13
perfect okay then my system mic is pretty good it's filtering everything
4:41:19
right all right yes this ordering of filter will be uh
4:41:25
same for all the requests yes the ordering also same for all the requests and we can basically define
4:41:32
this order okay we can print the order right now this is basically the order if i want to print all the orders just
4:41:38
right here then i just need to write one log and that will show you okay this filter
4:41:43
is in the is is in the order one this is in the order two this is in the order three so if i want to insert a filter in the
4:41:50
order number four i can do that okay and i'll be telling you that uh you know the lip that's gonna be very very easy
4:41:57
that particular order i could have show you uh if i would have spray use springboot in springboot that is one line of code
4:42:03
but here also we just need to set up the logger maybe we can just do it and then i can put that in the log
4:42:08
log statement and you can see the ordering just right here in the pre i mean spring security is gonna print the order like okay
4:42:15
and this is gonna be in the number one this is gonna be in the number two this is gonna be in the number three just like that but right now so i can you can think
4:42:22
like this is just an order and you can if i want to insert a particular filter before of this
4:42:27
particular filter then also i can do it but yes the ordering is pretty important like you know let's say if i want to create a
Developing a sample filter (AuthenticationLoggerFilter)
4:42:34
filter and i i want to log something i just want to log about
4:42:40
the once the authentication happen i want to create a filter and i want to put the
4:42:46
information regarding uh the authentication object so obviously the authentication is
4:42:53
happening here after that basic authentication filter only i need to add my filter right maybe i can just give you a simple
4:43:00
example we're gonna talk about filters more in the next session but maybe
4:43:05
i have some different plan for today but maybe i'll just give you a simple example let's say uh i'll just create a class
4:43:12
called logger creator let's say authentic my uh authentication
4:43:22
logger filter and i'm gonna put it inside a package called
4:43:27
com.seleniumexpress.filters and right here basically
4:43:34
i'm gonna um i'm gonna first you know this is gonna be a filter
4:43:41
so implements filter okay so this is going to be my
4:43:48
filter now here what i can do i can hover on this
4:43:53
i can add the unimplemented method so in the filter we'll have only one method that's called do filter
4:43:59
basically this is the servlet filter java extra related filter right so now there are three three attribute
4:44:06
one is called servlet request this is basically the request information that coming to your server
4:44:11
then the servlet response this is basically going back to the user again so whatever you want to add add to the
4:44:17
response object you can add it just right here and you also have the filter chain okay and filter chain is basically
4:44:23
what this guy this guy right here let's say i will be adding the
4:44:29
filter to in this position or in this after the csrf filter i will be adding my filter
4:44:35
and after that you know i want to pass that same request and response object to the next printer logout filter then
4:44:42
same request and response object will be passed to this one then this one just like that the request and response
4:44:48
object will be passing to the next filter and the way i can tag it the way i can tag this particular filter
4:44:54
my authentication logger filter to the chain by just doing a chain dot maybe add filter or something
4:45:02
okay chain or chain or do filter maybe so basically what i can do once i can write
4:45:12
your stops here and once done i can do chain dot do filter
4:45:20
and you can see the do filter is basically gonna take two things one is gonna be your response
4:45:28
pass it here response object and sorry request and response pass it here request and response
4:45:34
hey guys sorry for the interruption actually i'm making this particular video while i'm editing the particular
4:45:39
series and i found that i should i should actually tell you one more thing before you proceed further with the
4:45:46
session so as you understand so far that i'm creating a new filter called my authentication logger filter
4:45:52
which is gonna implement the filter interface and i as i have told you previously the filter
4:45:58
means before we hit any request for an example i'm here in my sign up page right so
4:46:05
whenever i'm gonna hit this url called slash sign up it will be going to the uh controller let's say login
4:46:13
controller login controller and it will be opening this up this last sign of this particular
4:46:20
method will be executed but before it is gonna hit this url first of all the flow will go to your
4:46:27
filter so before any of your requests will be invocated
4:46:32
before any of your controller method will be invocated the flow will come to the filter i think
4:46:38
you understand this and right now inside the filter if you want to do any kind of logging
4:46:44
if you want to do any kind of validation you can do that right because the flow is coming here first
4:46:49
for an example uh you know before i tell you the requirement or before we implement the requirement
4:46:55
that actually we are implementing right now in the video before that just keep that in mind okay for an
4:47:00
example there is a sign up page okay this is a sign up page okay so here you have username and password
4:47:06
right let's say someone is giving an username okay let's say someone is giving an username here called
4:47:12
ob okay now if you want to validate this username let's say the username should be at least top 10
4:47:20
character before you do a sign up whenever you are doing a sign up make sure that the username the first
4:47:26
letter of the username is the capital letter if you have a rule like this and if you want to validate
4:47:31
this input okay what you can do you can basically have a filter for an example i have this particular
4:47:37
filter created called my authentication logger filter and here as you know that whenever i'm
4:47:43
gonna hit a request whenever i'm hitting this last signup request whenever i'll do a sign up this is gonna
4:47:49
be a http request made to my server so i will be having a
4:47:54
request coming to my server and that request i can copy it or i can
4:47:59
i can have it just right here so you can just do request right here you can just do
4:48:05
request control space and you can let's say you want to get the
4:48:11
get the request parameter get request or get parameter okay so from the
4:48:17
request right now i'm getting the parameter let's say right now i want to capture
4:48:22
this particular username field whatever someone is entering here i want to capture that then how i'll be capturing this is my
4:48:28
signup form in my signup form what is the username the path of the username is username so this is gonna be
4:48:35
the path for me you can basically copy this particular path you can go to your
4:48:40
you know you know logger you can you you can go to your my authentication logger filter
4:48:46
in your filter from this request from this servlet request you can basically do
4:48:53
user name okay you want to get this particular parameter from the request which is coming to your
4:49:00
application if you're gonna do that and if you're gonna do control one and assign it to a new local variable
4:49:05
you can have a capture or to that particular username just right here for example if i'm going to print this username
4:49:11
right now it's just out let's say i'm gonna do printing
4:49:17
username and let me concatenate this username just want to let you know that here from
4:49:24
the request which is a servlet request from this request i am able to
4:49:30
capture the parameter which is coming with that request for example whenever we are going to
4:49:36
enter something here and whenever we do a submit then there will be a request will be coming to my server which is going to be
4:49:42
a servlet request and that request i can capture it with a filter before the request actually go to the
4:49:50
handler method before the request before this particular request actually served by one of my controller
4:49:58
handler method before that only i'm capturing here and i'm capturing this username here by doing getrequest.getparameter right
4:50:05
now if i'll do a control s just want to let you know just want to show you that i'm able to capture that username in the filter
4:50:11
okay so right now for an example if i'll be going to here and i have given some random name and
4:50:16
password if i'll do a sign up okay so there is some error i really don't care about this because
4:50:21
uh basically uh you know i'm just recording this particular video after so many days and obviously my users
4:50:28
table right now is not available in my database that's why it's giving me a problem that's not not actually a
4:50:33
problem let's see that whether i'm getting that log or not so where is the log
4:50:38
now there you go the parameter username is of elash so i want to show you that your your
4:50:44
filter got executed first before the request hit your url it first came to the my
4:50:51
authentication logger filter and from this request you are able to page the username
4:50:57
right you are able to paste the username from the request by doing a request.getparameter okay and right now as you have the
4:51:04
username as the username is available just right here inside the filter with this username you
4:51:09
can have some validation logic and you can just validate right now if username the first letter
4:51:15
is starting with a capital letter then only i will make sure that request will go further
4:51:20
otherwise i'll throw an exception here only right you can handle those kind of scenario before you're
4:51:25
gonna hit your actual handler method you can do any kind of validation any kind of thing
4:51:31
any kind of business logic you can just do it or implement it just right here
4:51:36
okay and one more thing guys this request whatever you are seeing this is a servlet request you can also
4:51:43
convert this request to a http request so by doing this you can
4:51:48
just make it a request and you can you can basically convert this request to a
4:51:54
http servlet request that is also possible right so
4:52:00
http servlet request right now you can just assign this control c and equal to
4:52:07
i have just casted let's say uh http request
4:52:14
okay and basically right now the servlet request i have casted it to the http servlet request
4:52:20
right now you can also do whatever you want to do this same thing also you can do again you can just do http request dot get
4:52:28
parameter what is that get request parameter what is that method name
4:52:34
get parameter okay get parameter and you can give your parameter for an example username and the things are going to
4:52:40
work fine as usually the way your things were working previously uh similarly the things will work so i
4:52:47
can basically print this one it will get you a username whatever the username you will be
4:52:52
inserting there so let's say username and also i can copy this again
4:52:57
let's say i also want to capture the password so password and get parameter of whatever
4:53:03
the parameter name that you are giving i think my parameter name is password in the signup form copy that
4:53:09
and go back to your filter pass your password here and there you go your username and
4:53:15
password right now you are able to log so can i log it right now just okay
4:53:20
let it let it be reload and then i can say this out and let's say
4:53:26
login username and password okay and from my http
4:53:34
request right now i have got my username and plus i can get my
4:53:40
password right so right now i hope that i'll be able to log my username and password
4:53:45
and if i am able to log it then obviously i can basically do anything with the saved name and password
4:53:50
this is what i want to tell you so can i go to my um you know i mean to my
4:53:57
signup form and if i'm gonna give a refresh and if i'm gonna you know
4:54:02
obviously right now if you're gonna see the log so right now obviously my username and password is null
4:54:08
and null whenever whenever i do refresh this particular page my request has been gone through the
4:54:14
filter chain okay and with that filter chain right now this particular filter is stacked
4:54:21
and by the time i did refresh there is nothing inside the username and password and that's why i'm getting null and null
4:54:28
here but right now let's say if i'll be going to here and if i'll be giving a username
4:54:33
as let's say selenium express and password is cell
4:54:39
express sign up now you can see that don't see the error that we are getting here that that is not the part of the
4:54:46
thing that i want to discuss but see the username and password we are able to capture here selenium express and cell xp and this
4:54:53
thing we are able to capture from the filter itself i'm inside the filter so that's the thing you have to
4:54:58
keep in mind the filter you can create this filter you can tag it to the filter chain
4:55:04
and now once this request and response whatever you want to do with the request and response
4:55:10
do that with that i mean you can retrieve something from the request you can add something to the response
4:55:15
responses while the request has been served whenever the response is going to be back to the client or to your browser
4:55:23
and the question is whenever a incoming uh you know request is gonna hit to your server those from those
4:55:29
requests or from those response you can add anything or you can just retrieve something from the request
4:55:35
or you can do whatever you want to do just like i did something just right here and then once you are done with that you
4:55:41
can just pass this request in response to the next filter by doing chain dot do filter so the next
4:55:46
filter will again do the work that is supposed to do by getting the request and response
4:55:52
right so make sure you understand this thing and right now let's get back to the concept that we
4:55:58
are discussing i hope you remember the remember the concept that we are discussing in the session sorry for the
4:56:03
break because i believe before you move to the next thing before we implement that logger right now what i
4:56:08
what i want to do here let me remove all these things okay these things were not there right
4:56:14
so these things i have only added right now now let's go back to the session wherever we are now let's learn to
4:56:22
create my authentication logger filter let's say someone whenever he's trying to authenticate himself at
4:56:28
that time if i want to print the authentication details of the user then how i'm gonna print that
4:56:34
okay so let's continue with our task and once done i can do chain dot do filter
4:56:42
and you can see the do filter is basically gonna take two things one is gonna be your response
4:56:49
pass it here response object and sorry request and response pass it here request
4:56:54
response right now i could have pasted the data from the request but i am not doing anything right now if i want to
4:57:00
let's say someone is giving something in the request from the request object only when someone is giving a request right
4:57:06
here whenever he is hitting login a request is coming to my server with that request if something is coming
4:57:12
the way i can validate it by taking it from here i can in the filter i told you right i
4:57:18
told you this see this diagram whenever something is gonna be first first whenever the request is gonna be hit here sorry
4:57:26
when the request is gonna be first hit your server that's gonna be your uh you know web request that's going to
4:57:32
be a http request right so that http request right now the authentication filter is doing what it
4:57:38
is converting to an authentication object okay so you know because it's need to
4:57:45
find the username and password from the from the http request if you are going to see
4:57:50
the control safety what is that filter name username password authentication filter this is
4:57:56
the filter which is helping us for authentication you can see this is also a filter but right now they have created abstraction
UsernamePasswordAuthenticationFilter : Code deep Dive : first insight
4:58:03
layer for us called abstract authentication processing filter either we can extends to this particular abstract
4:58:09
class to create a filter or we can see this one should be extends to genetic filter pin and this one may
4:58:16
be extends to filter right so there are two layers right now so basically we are directly
4:58:22
implementing the filters but they have some abstract class because they have given some kind of functionality
4:58:28
if we are going to use guys let me repeat one more thing this username password authentication
4:58:33
filter is a filter right but if you're gonna do control
4:58:38
o on this and if you're gonna look for do filter method you will not find the do filter method
4:58:44
right here because this username password authentication filter as i said is a spring implemented filter
4:58:51
and they have a abstraction layer that's called a abstract authentication processing filter if you'll be going
4:58:57
into this filter which is a super class of your username password authentication filter
4:59:03
inside this filter if you're gonna do a ctrl o and if you're gonna do a do filter here you will get a do filter
4:59:09
right because if they set you just now i said you right abstract authentication filter is again
4:59:15
uh extending to generic filter generic filter is implementing the filter interface
4:59:20
right so i hope it is making sense so indirectly username password authentication filter
4:59:26
is extends to abstract authentication filter abstract authentication filter is
4:59:31
implementing generic bin filter and generic bin filter is implementing the filter interface and one more thing
4:59:37
to remember over here in your username password authentication filter you don't have any do filter
4:59:42
method so while you are debugging the code you don't get confused so if you want to see the do filter
4:59:48
method go to this class do a ctrl o and you know that you should have a do filter method
4:59:54
inside a filter interface because in the filter interface as you guys know already
5:00:00
inside the filter interface we should have a do filter method so there we go we should have a do filter method which
5:00:05
is a abstract method so every filter any filter okay any kind of filter which
5:00:12
is gonna implementing the filter interface which is a standard in servlet that you know if you want to
5:00:18
create a filter you have to implement the filter interface and if you're gonna do that make sure that you we have a do filter method and
5:00:26
we have to override it so do not get freak out by looking into this particular username password
5:00:31
authentication filter well is it a filter if it is a filter why don't i have the do filter method
5:00:36
because we got that here inside the abstract authentication processing filter and inside this filter if you're going
5:00:42
to do a control or do filter you should get a do filter method and inside this do filter method
5:00:49
there is one line of code which we'll be seeing later and you can i think right now you can understand this pretty much better
5:00:55
you can see do filter method servlet request response just now i told you they're
5:01:01
converting the request and response which is a servlet request and servlet response to http request and http response is
5:01:08
right here uh the request and response which is a normal servlet request and server response
5:01:13
they're converting it to the request and response right now using this request and response we are doing the authentication
5:01:20
for an example the do filter method internally call a method called attempt authentication okay it
5:01:27
basically call one method called attempt authentication where it passed the request
5:01:32
and response object you can see http server request and response object it is it is
5:01:38
finding here and this request and response object it is passing it to a method called attempt
5:01:43
authentication and if you're gonna do find a implementation of this particular method if i do click here open implementation
5:01:50
see where we can we came to username password authentication and there you go you got the
5:01:55
attempt authentication method inside the username password authentication filter and inside this attempt authentication
5:02:01
method we have a request object and response object http software request http server response
5:02:07
from this request object right now we are pasting the details and we are doing the login how let's
5:02:13
continue but one funny thing is that here we don't have any do filter because do filter has overwritten right here
5:02:20
inside this abstract class but here you can see there is something called attempt authentication see request and
5:02:27
response this is going to be http servlet request and servlet response so basically from
5:02:32
this request and response so they are getting our username and password see how they are getting our username
5:02:39
and password click here so username password they are getting here right username how they are getting
5:02:44
it obtain username they have created a method and they are passing this request what is this request
5:02:49
uh http servlet request click on this obtain username so this is the method it's gonna take
5:02:54
the http servlet requests as parameter then they are doing request.getparameter
5:02:59
username parameter whatever that form attribute is from that they're basically facing the
5:03:05
username and just like that if you're gonna go back to your method uh this is gonna be your
5:03:11
control o again attempt authentication just like that they have created one more method called password method
5:03:17
they're passing the same request object then basically they're getting the password if i click on here
5:03:22
they are doing request dot get parameter they're getting the password back now go back again now here once they get
5:03:28
username password they are creating an authentication object by passing in the username and
5:03:34
password so if i'll hover over here i got a constructor here for this authentication token if i go into this
5:03:40
class i should be having a in a token here which is gonna take a print spell
5:03:45
and the credential which is gonna be of object type it will give them it is gonna create a authentication
5:03:50
username password authentication token right so basically they are creating the token object because right now that need
5:03:56
it because the authentication filter job is what to authenticate okay authentica this is the
5:04:02
authentication filter right username password authentication filter the job of this filter is to authenticate your
5:04:08
you know username and password but right now let's say i do i do have a very simple requirement i don't want to paste anything from this
5:04:15
request and response i just want to log it once the authentication has done let's
5:04:21
say the authentication will be done here username password authentication filter
5:04:27
once the authentication has done or after the basic authentication filter once the authentication has done
5:04:33
i want to log i want to log delete you are there in the call or you are
5:04:39
disconnected delivery he was he was he was okay okay okay no problem he'll be back
5:04:46
okay so my my goal here is guys once the authentication has been
5:04:51
done i just want to do what i just want to you know log
5:04:58
the information regarding that authenticated user like let's say uh josh
5:05:04
is trying to login okay yours is trying to log in now yours is a valid user the username
5:05:11
of the username and password authentication filter will authenticate yours why because let's say i'm giving yours
5:05:18
and let's say yours one two three as username password let's say i got this data in my database whenever he is
5:05:23
trying to do a login he'll be logged in how he'll be logged in who is who will be
5:05:28
why the call got disconnected i don't know okay anyhow so right now what i was trying to
Implementing the filter logic
5:05:35
say here so basically i'll be giving the username and password whenever someone is doing a login if it
5:05:42
is a valid user then this guy will be authenticating username and password authentication
5:05:47
filter uh okay if it is a rest service then basic authentication filter will be authenticating the uh the user
5:05:54
yash after he got authenticated right after this filter i want to create a logger
5:06:02
okay i want to create another filter that filter job is not to authenticate anybody
5:06:07
not to handle any kind of exception not to do any kind of auditing that filter job is to lock what it is
5:06:14
gonna lock it is gonna log the authenticated user information
5:06:19
let's say i want to print the username just i want to print his uh let's say
5:06:26
the authorities that he has okay then how i'm gonna do it so in that purpose i'm creating this my
5:06:34
authentication logger filter here my job is here my job is pretty simple
5:06:39
i want to create this guy now let's say request response
5:06:46
and now what i'll be doing
5:06:54
here i don't want to do anything with this request and response i will just pass it to the next filter
5:06:59
simply but here i'll just try to log something how i'm going to be logging where is my
5:07:05
authentication object once the authentication will be done if i have that uh you know where is that
5:07:13
key note okay here now the authentication object will be there inside the security context folder once
5:07:19
this particular process is done so basically my filter will be working just after this
5:07:24
this particular things happen right so authentication object will be here then inside the context folder
5:07:30
i can pull this object and i can find the authenticated user information so what i can do i will be placing my
5:07:38
uh in a filter right after the basic authentication filter or right after this username password authentication
5:07:43
filter so here i'll do what before before i put my filter right here i can
5:07:49
write some logic here let's say from the security context holder security context
5:07:56
holder that's where that particular object will be security
5:08:02
context holder dot get context dot right now i can see if i do
5:08:09
get a dot i'll just do get authentication now this is gonna give me the authentication object right
5:08:15
so i can just do ctrl 1 on this assign statement to a new variable now
5:08:21
this is going to give the authentication object now from this object this is going to be
5:08:26
basically user authentication object and now i can simply log something if i
5:08:34
want this out then i can do
5:08:39
if first of all let's have a null check otherwise if the authentication object
5:08:44
will be null then we'll be having null pointer exception so let's say if user authentication not
5:08:50
equal to null then uh let's try to log the user i mean
5:08:56
information let's say user authentication dot get credential is going to be getting
5:09:01
the credential uh let's say i'll only get the name i can to get the name either i can use
5:09:07
get principle dot truestring or this is gonna be returning an object but that object is gonna be the user
5:09:14
name and also we can directly use get name that's gonna be returning a string which is gonna be a principle that means
5:09:20
the username so i can let's say i can do this maybe i can
5:09:25
write something just right here that user
5:09:32
name is something and then after this i'm gonna say password
5:09:39
let's not print the password let's say uh roles of the user is
5:09:45
then i'm gonna print uh from the user authentication object
5:09:51
i'll do dot and i'm gonna do get authorities now that's gonna give me all
5:09:56
the authorities and this is basically gonna give me the collection object and let me directly print the collection
5:10:01
obviously i know i have only one authority in my database uh for for the user of the last if you guys remember
5:10:09
what is the database i got only one object sorry one row and i got only one role for him it's
5:10:15
called admin we can have multiple but we have only one role right now so right now if i'll go back so right
5:10:22
now i'm done so this is if the authentication object will not be null then obviously you know we'll be able to print it
5:10:28
now after printing i don't want to do anything with the request of that i don't want to do anything with the response of that
5:10:33
if i want i'm surely can do but right now i'm not doing because i'm just creating a simple object
5:10:38
sorry simple filter maybe next time whenever we'll be writing a complex filter we'll be using this request and response
5:10:44
object right now once the filter is now once everything done once i write whatever i want to write here whatever i
5:10:52
want to do here i can simply pass this request and response object inside this do filter
5:10:57
method so that's going to pass the request and response object to the next filter in the filter chain
5:11:02
then all the other filter again gonna take the request and response object and keep doing the work that they want
5:11:08
it to do or they're supposed to design for like you know this filter is designed for this region this filter is
5:11:14
designed for some other reason they can do whatever they're supposed to do right there
5:11:19
so now i have successfully created a filter now the next thing is that i'll be
Adding the custom filter to the spring security filter chain
5:11:25
adding this filter to the filter chain and to do that i will be going to
5:11:30
the you know my configuration file where is my configuration for first of
5:11:36
all let me close all these things i will be going to my configuration file
5:11:45
config myappconfig my security config i can open the
5:11:51
security config and basically this is the method
5:11:56
that we have configure method here we can add the filter now i i told you right you can see we
5:12:03
have different method called add filter add filter after add filter
5:12:09
8 if you want to add a filter in a particular position then we can use this one if i want to
5:12:15
add a filter after a particular filter then i can use this particular method if i want to add a filter before the
5:12:21
particular filter then i can use this particular method now let me go with add filter after
5:12:26
okay it is going to take two variable so basically right now i want to add the
5:12:33
filter after username password authentication filter okay so right now what i can do i can
5:12:41
just create new username password authentication filter this is go sorry
5:12:48
sorry so my filter name is sorry sorry sorry what i did ctrl shift
5:12:54
ctrl shift o to remove all the unnecessary imports let's go there i'm sorry sorry not
5:12:59
username password authentication filter what is my filter name my filter name is
5:13:04
my authentication logger filter let me copy this name let me go there and let me do
5:13:10
create my authentication logger filter object control shift or to have the import and
5:13:16
then null this this one will be what hover over this the first one the filter you want to
5:13:22
include then after what filter you want to include after filter
5:13:28
then i want to add this particular filter after let's say a basic authentication
5:13:33
filter or username password authentication filter this both filters are responsible for authentication one is form based one is
5:13:40
based on basic for authentic authentication maybe after basic authentication filter i can add it
5:13:46
so let me add it um basic authentication filter dot class
5:13:53
okay after this filter add this particular filter and okay no need to give semicolon there
5:13:59
you go now let me do control s and uh let me see whether
5:14:04
my filter is right now added here okay then we can test something initializing reloading done
5:14:11
now let me close it now first of all whenever i give any kind of request
5:14:17
obviously my filter chain will be initialized so now let me do enter let's see whether
5:14:22
my filter is there there you go after basic authentication filter
5:14:28
you got your filter the one that we have created right after this right right after basic
5:14:34
authentication filter if i want to put this before a basic authentication filter
5:14:39
just do one thing go to your config file again and instead of saying
5:14:45
add filter after just say add filter before now what day
5:14:50
what it does mean that put this particular filter before basic authentication filter right now
5:14:57
you can see my authentication filter will go before basic authentication filter let's see
5:15:02
whether that is happening or not let me wait for the reload
5:15:08
and i will just clear the terminal and then i can go there and i can hit
5:15:16
this url again let's see where it is now see my authentication logger filter
5:15:22
is just right before the basic authentication filter making sense so basically the ordering see the
5:15:28
ordering after username password authentication filter we got my authentication filter that's
5:15:34
because inside the configuration class i'm saying wherever the basic authentication filter is
5:15:39
before that are this particular filter called my authentication logger filter that's why my authentication logger
5:15:45
filter is before the basic authentication filter making sense so far now let's see the
5:15:52
job of that particular filter if i will go back to where
5:15:57
if i'll be going back to um my authentication logger filter here i'm
5:16:03
trying to logging in some information right now what i supposed to do let's see that
5:16:09
whether these things are working fine so whenever i'll be hitting the request obviously you know i i can see that
5:16:16
logger let me first uh try to do what uh if i will be hitting any if i'll be
5:16:24
trying to authenticate something let's say right now why that particular logger is not there in the console because i
5:16:29
i had a null check right right now whenever some url i'm hitting let's say if there is a slash url i'm
5:16:35
hitting that url is not authenticated if there is no authenticated this particular guy will not do anything
5:16:42
if it will not be doing anything then obviously if i will go back to that
5:16:47
particular slide obviously this object will be a null object there won't be any authentication object will be there okay
5:16:54
that that object will be null inside the security context folder and obviously i have said here
5:17:00
inside the config sorry inside that filter my authentication filter i've said if
5:17:05
user authentication is not equal to null then only just log it so now let me try to authenticate
5:17:11
it so that this one will not be null if it will not be null obviously this particular condition will be executed
5:17:17
and hopefully we will be getting our desired uh you know logger printed in the console
5:17:22
so i have used system.out.println you can use your logger you know logger dot info you can
5:17:28
do that okay so now let me go to my login page i can try to log in with obvious
5:17:36
and obi one two three four five six sorry this will not be there this is the
5:17:42
invalid one ob one two three four five six valid username is this one
5:17:48
login there you go you can see right now you got something in your console why
5:17:54
because that particular filter does it work my authentication logger
5:18:00
filter right now it is just helping you to log your information and you have right now successfully
5:18:06
created a filter and this filter do filter method is getting executed and obviously you you put that in an
5:18:13
order and after this particular filter this particular filters will be executed
5:18:18
and obviously this built in this filter we are not doing any kind of thing we are just trying to simply logging
5:18:23
something so the responsibility of this filter is not to protect you from something but it is just to audit i mean
5:18:30
do some auditing or logging right so there's a simple use case we have just created a simple filter by
5:18:36
overriding is do filter method as always three request request
5:18:41
response these are the simple request that we have and this is the i mean this is the
5:18:47
request whatever we are getting from the web browser response whatever we'll be giving back to the web browser if i want to add
5:18:53
something to this filter chain the chain of filter this guy okay this guy into this guy uh i mean
5:19:01
if i want to tag it inside this filter chain then i can write like chained or two filter pass in
5:19:07
the request and response that means once i tag it wherever this particular filter here
5:19:13
i mean will be you can see now my filter will be right here now from here it will pass
5:19:20
the request and response object as usual to the next filter so whatever the
5:19:25
work they're supposed to do they can keep doing by using that request and response of
5:19:31
that so so far i'm good you guys understand
Understanding SPRING_SECURITY_FORM_USERNAME_KEY /PASSWORD_KEY
5:19:36
sir i have one question okay suppose whenever we are trying to do
5:19:42
login when we click so in the previous lecture you said
5:19:48
it is mandatory to define username as username input filtername that is and the
5:19:54
password should be password so can we override that and what will happen if we override that
5:19:59
that attribute you are saying uh like uh the why i mean in the username password or
5:20:04
authentication name of the input filter name of the input field whenever we design
5:20:11
so that parameter name right username and password parameter name from the request only we are facing that's that's
5:20:17
one you are saying right yes sir i'll have a discussion on
5:20:22
that maybe after two or three sessions right so don't worry about it all right
5:20:28
guys so the question that yes asked will be discussing in details in the future video
5:20:34
but only few thing i want to show you here so this is my login page i'm giving a username and i'm giving a
5:20:40
password and i'm doing a login okay and while we are building this login page i have told you that
5:20:46
we have created our custom login page and while we are creating a custom login page
5:20:51
we have given the name as username and the password parameter is password right and i have told you guys
5:20:58
you have to give the username and password parameter as the username and password and it
5:21:04
should be exactly same as the username and password otherwise the authentication will not happen why is that
5:21:11
well the reason why i've told you to make it exactly same like username and password the
5:21:17
reason behind that i'm going to explain you in a in a minute so if you're going to see here in the login
5:21:23
okay i got this to fill username and password whenever i am giving my username and password to a login that
5:21:30
is basically getting handled by a filter and you know about that filter is called username password authentication
5:21:36
filter if i'll go into that so obviously the username password authentication
5:21:41
filter should have a do login method so we do not have a do filter method here i'm sorry it's not a do login every
5:21:48
filter should have a do filter method and we do not have a do filter method just right here so
5:21:54
how basically the username and password authentication filter logic works as i have told you the do filter method
5:21:59
is available here inside the abstract authentication processing filter if i'll be going over here and if i'll be doing a ctrl
5:22:05
o and do filter and here we got a do filter and the do filter as usual takes a
5:22:10
servlet request servlet response and the filter chain has three parameters and from the
5:22:16
request and response right now as it is a simple servlet request and service response we are basically casting the request to
5:22:23
http servlet request and http servlet response and obviously http servlet response and http servlet
5:22:30
request has some more uh advanced feature than the normal servlet request and servlet response
5:22:36
okay because uh http servlet request internally you know if you'll go to this this is
5:22:41
basically exchanged to solve that request so obviously we can cast this one right so that's why this request and
5:22:47
response object that you see over here as i said we have casted it to the solvent request and place it here in the
5:22:52
request same as the response we have casted it to servlet response and paste it just right here and the do filter method is basically
5:22:59
internally have a call and that call is just having here and here it is basically trying to do a
5:23:05
authentication okay so whenever we are going to pass in our username and password whenever we do a login is basically
5:23:13
trying to do an authentication and that authentication will happen by this abstract authentication processing
5:23:19
filter class and basically here the do filter method is executing the attempt authentication method
5:23:25
by placing in or by passing in the request and response object that we got
5:23:30
just right here request and response only see this piece of code over here don't see here and there okay so we got request
5:23:37
response coming from http celebrate request and response we got this request and response right now pass into the attempt authentication
5:23:44
and this attempt authentication is going to help us to get a valid authentication object and in this
5:23:50
case it's a username password authentication token object so the way we are generating the
5:23:55
username password authentication token or our authentication object by using this method so if i'll be going
5:24:01
to the implementation of this particular method as usual you know about this this particular method is inside the
5:24:07
username password authentication filter which is the filter which get executes which get executed
5:24:13
whenever we try to login when bypassing in our username and password whenever we do a login basically you know this is the filter
5:24:19
username password authentication filter which basically handles the request and our attempt authentication method
5:24:25
is the method which is going to help us to create an authentication object and this is basically returns
5:24:31
authentication object so the way it is basically creates the authentication object by reading the parameter that we are
5:24:37
giving this right here the username and password and the way it is going to read the parameter obviously you know these
5:24:43
parameters will be available in the request whenever i do a login this is going to be a new request to my
5:24:49
server and right now the username password authentication does what is basically try to obtain the username
5:24:56
and obtain the password from my request object and there you go that's my request object http servlet
5:25:01
request it got that parameter and right now in this parameter the request is available now my request
5:25:06
parameters are available so it's try to obtain the username just right here by using this method obtain
5:25:12
username passing in the request and that method is basically giving it a username back now if you're gonna go to this uh i mean
5:25:20
implementation of this obtain username method if i'm gonna click here you can see the opt-in
5:25:25
username method is accepting a request and from the request we are doing request.getparameter of
5:25:31
a string okay the string name is username parameter okay this doesn't look like a string
5:25:36
right it look like a constant so what is the string name can i click over here and there you go
5:25:41
the username parameter is basically the key and what is this key click over here and this is the string
5:25:48
and the string name is username and see that the username parameter is by default defined by spring is
5:25:55
username that's why i have told you that while you are creating the login form the
5:26:00
username field here you should mention here username because the default is gonna be username uh and
5:26:06
that's how the spring security framework identified that well this is the username that someone is
5:26:12
providing just right over here okay and similarly the password okay whenever you provide both the username
5:26:18
and password whenever you do a login so you basically go to the username password authentication filter the
5:26:23
attempt authentication method and in this method this is how we pass the you know request
5:26:28
object to the obtained username and that is basically going to get us the username by looking into the request
5:26:36
parameter called username and same as the password if you're going to click over here and you can see we're passing in the
5:26:42
request and from the request is trying to find the parameter and the parameter name is password
5:26:47
parameter if you're gonna click over here you can see that this particular parameter is assigned to spring security
5:26:53
from password key and what is this key we're gonna click over here the key is basically password so the
5:26:59
default key that we are using for our username parameter and the password parameter which is later
5:27:05
used by this two method to obtain the username and obtain the password is basically these two key which has
5:27:13
been defined inside your username password authentication filter and the default key our username and
5:27:19
password for the parameter name that we should be using and that's why in the login.jsp
5:27:25
form whenever we created the login or the custom login form we have gone with the key called
5:27:30
username and password and well there is a way to override it and as you can see over here
5:27:36
right now you can also see the documentation login form must present two parameters
5:27:42
to the filter or to this filter this filter needs two things and two things should be present here
5:27:47
and the first thing is gonna be an username and the second one is in password and the default username and the
5:27:53
password parameters named to the user are contained in the static fields and these are the two
5:27:59
key that we have called spring security form username key and spring security
5:28:05
form password key and these are the two key which has been initialized to username and password by default but
5:28:11
well we can actually able to override these two things and i'm gonna tell you about that
5:28:16
things later but for right now you just have that in mind that you know the default key that
5:28:22
we have here is username and username and password that's what our username password authentication
5:28:28
filter uh you know work with and with this thing only this particular filter work with inside
5:28:33
the attempt authentication method and right here it is obtaining the username and password from the request
5:28:39
and while that time it is using this key to obtain those things from the request parameter
5:28:44
and with that key once the username and password has been retrieved right over here using this
5:28:51
username and password it is creating a new username password authentication token it is building an authentication token
5:28:57
by passing in the username and password that we are getting from over here and this is basically our username
5:29:03
password authentication token object we are building here and as you guys know username password authentication token is the token
5:29:10
uh basically is the implementation of the authentication interface and you know that right if this
5:29:15
particular token if we'll go over here this extends to abstract authentication token it will go over here
5:29:21
this this implements to authentication interface so basically i i keep telling you about this though now
5:29:28
remember this right now our attempt authentication returns the authentication object but that's an interface the
5:29:34
default implementation to that is username password authentication token and that's what we are returning right here okay
5:29:43
this auth request perfect so because we are getting this request then we are sending this request to the
5:29:49
manager and obviously the manager authenticate method will return you the authentication object and that's what we are returning just
5:29:56
right here which is your authentication object this line will again come back to this but i hope you guys understand
5:30:03
this two things that they have written just right here pretty simple isn't it now we can change
overriding the spring security login form default username and password parameter
5:30:10
that username and password in that form right anyhow we are not using the default schema of the string
5:30:15
yes we can
5:30:28
[Music]
5:30:52
so [Music]
5:31:46
but that's a nice question filter good catch i mean i'm saying there's a nice question filter there's a nice question here
5:31:52
thank you all right so basically [Music]
5:31:59
okay so so far are we good with all this filter i mean some a basic impression uh did you got
5:32:06
on filter i mean did you get a basic impression on filter like how the stops work
5:32:12
yes okay perfect so yes we have another method
5:32:18
like add filter right so where exactly it will add that particular filter now before and after yeah in the current
5:32:26
position i'm going to talk about that i'm going to talk about it i'm going to explain this filter pretty much in a you know by showing you
5:32:32
some diagram slides i'll do that maybe in the coming session uh you know the lip and i'll i'm gonna
5:32:38
i'm gonna tell about all the methods that we have and i can also show you some complicated
5:32:44
examples so basically this is a basic understanding that i want to give you on filters basically
5:32:50
today i don't want to talk about filters but yeah you ask the question i feel like you know
5:32:55
let's talk about this maybe tomorrow i'm going to talk about the custom authentication provider how we
5:33:00
can create our own authentication provider and then we can again come back to filter and then we can go
5:33:06
to you know some other topic in saturday sunday if possible or i'll just stop it and again we'll
5:33:12
start it maybe sometime later okay so let's see till now we are good
5:33:18
with all this stuff yes okay okay
5:33:23
so basically this is pretty much enough okay but you know i just want to give you some more knowledge so let's see
5:33:30
i mean whatever i have with me i can just give you those things perfect so you can stop recording if you
5:33:36
want karthik
5:33:42
[Music]
Ep-19 - Building custom AuthenticationProvider
5:34:15
okay all right so let's get started basically guys before we get start let
5:34:20
me uh tell you something that my system is not working it's not
5:34:26
functioning today i mean there is some issues with my you know browser ssl
5:34:32
i was just trying to explain um this uh security ssl stuff to one of my
5:34:38
angular guy he has some problem i just you know went with the flow and i did some lot of configuration with my system
5:34:45
and i don't remember what i changed so basically what is happening right now whenever i'm deploying any particular
5:34:51
project right now let's say i'm deploying it so basically it's asking for a
5:34:58
you know ssl it's just directly moving it to uh see it's saying that okay pace
5:35:06
load failed because an ssl error happened this is uh looking for a https request
5:35:12
instead of a http request so yeah so i just had some configuration
5:35:17
with my tomcat server and then i just created some keys and i was just trying to explain him and then
5:35:23
something you know i just messed it up so i'll just try to figure out any how i
5:35:28
can solve one of my you know patch today in the afternoon so
5:35:34
uh what i am planning to do or let me explain some concept and i'll just tell someone of you to code
5:35:40
and uh karthik are you free today to code i always still the office is going up
5:35:48
okay anyone else is free to code i mean who who will have a less background noise so
5:35:55
the topic for today is gonna be pretty simple so basically we are going to talk about
5:36:01
our authentication provider will be creating a custom authentication provider okay so
5:36:08
basically if you remember in our project so our source main java if i'll go to
5:36:16
um controllers uh i think we got a hello world controller we have secured all the
5:36:22
endpoints here and right here in the service we have created a customer user detail service impl and we
5:36:30
have given the implementation just right here to this particular service impl and
5:36:35
basically if you guys remember if you are if you guys remember our diagram then we are using user detail
5:36:43
service right here i mean to paste our user details so right now as i have told you
5:36:50
previously that we can have multiple authentication provider isn't it for an example we can have form
5:36:58
authentication provider we can have face game authentication provider we can have there's a thumb impression
5:37:04
authentication provider we have otp authentication provider we can have many authentication provider
5:37:09
right now the one that we are using here um that spring is battery for creating is
5:37:15
called the dow authentication provider so now today what i'm going to do let's
5:37:20
completely omit this particular layer dow authentication provider and let's create our own authentication
5:37:27
provider okay i don't want to use all these things right now the user data service and the password
5:37:33
encoder internally getting used by the authentication i mean by the dao authentication provider
5:37:39
with the which is the internal implementation of spring framework okay spring security
5:37:44
has created this dow authentication provider for me but i just want to completely eliminate
5:37:49
this data authentication provider okay so basically how how we're gonna do
5:37:55
that okay so my intention here is if i'm gonna go to here here the
5:38:02
authentication provider this is gonna be my number fifth step this is gonna be my number six state and
5:38:10
this is gonna be my number seven uh stage right let me say security uh context holder
5:38:18
so now what i'm gonna do basically i'm gonna completely remove uh you know those user details and
5:38:24
password encoder those two layers that we used to have because our dow authentication layer used to use those particular thing
5:38:32
right now what we're gonna do we are going to create one of our own authentication let's say we can we can create a otp
5:38:38
authentication for a otp verification a tomb of the authentication provider for a thumb
5:38:43
impression verification but right now let's start from a form authentication provider let's say
5:38:49
someone is trying to authenticate using a form and you know how we
5:38:54
how we are going to code that out before we before we do anything okay before we do anything
5:39:01
today let me right now do one thing let me do control c control b and to this particular slide and today
5:39:08
we'll be building something of this we'll be building a form authentication provider
5:39:14
this guy so to do that what we will be doing obviously you know that right we can create an authentication provider
5:39:21
i just want to give you a little bit of brief so this is the authentication manager which is going to
5:39:26
call the authentication provider this is the dow authentication provider which is the default implementation will be
5:39:32
removing it and inside the authentication from provider right now we got these two methods right now let's
5:39:39
say i don't want to use this default authentication provider let me do ctrl c ctrl b
5:39:44
and let me move it to somewhere here and now what i'll be doing instead of dow authentication provider
5:39:50
let me say my custom home authentication provider
5:39:58
okay now if i'll be creating this particular class then i will be using i will be
5:40:05
overwriting these two particular methods right here isn't it one is gonna be the authenticate method
5:40:10
which is where i'll be writing my authentication logic and one will be the supports method which is
5:40:16
gonna i mean uh search for whether the particular type of authentication that user is trying to do
5:40:22
whether that's the ports or not and i told you right if i'll go back to my code
5:40:29
i told you one thing i have created few providers
5:40:35
just for demo that day let me close everything i have created few providers let me go
5:40:42
there and you can see there are three providers right now fastcam authentication provider thumb impression authentication provider
5:40:49
username password authentication provider so uh okay so we got we just need to
5:40:55
create one class just like this class name can be anything and we have to implement the authentication provider interface
5:41:01
and there we will be having two methods and we we have to write our logic right here
5:41:07
oh well there is a mistake here we don't have to man you know what what i did here we
5:41:12
don't have to you know this equals method is going to be a little bit different so did i have the same mistake
5:41:19
everywhere thumb authentication provider dot class no it's not going to be
5:41:24
authentication provider.class this is going to be your authenticationtype.class let's say um your authentication type
5:41:31
you know username password authenticationtoken.class it's going to be just like that anyhow now these are these are something
5:41:37
where i'm going to delete these three files whatever idea that you had
5:41:42
for the last three four station will be enough let me close all the authentication provider i have deleted
5:41:48
everything so now i can create a authentication provider right now first i'm gonna give you some idea then
5:41:54
yes you can tally the same thing okay you are gonna run it for me i'm gonna send it this particular project to
5:42:00
you and we'll run it in your machine okay so right now only one thing i'm gonna do
5:42:08
i'm gonna create a new class here the class name is gonna be
5:42:13
let's say uh what is the class name let's say this authentication provider is gonna be
5:42:20
for the home based authentication i cannot run my application right now but so far you know whenever we deploy our
5:42:28
spring application we get a login form right so if someone is giving the input right there
5:42:34
as a username and password this is the authentication provider which is gonna authenticate a particular
5:42:40
user okay so right now the intention here is this is gonna be my
5:42:46
custom form based authentication provider
5:42:52
let me take a name just like this so this is going to be my authentication provider
5:42:58
and in this class first job is i'm gonna implement
5:43:03
the authentication provider interface just right here okay so there you go my custom
5:43:09
authentication provider implements authentication provider now i can hover over here i can add the unimplemented method and
5:43:17
here i'll be getting two methods here i have to overwrite now i told you there are two methods now i will be
5:43:25
doing first thing is inside the authentication write your authentication
5:43:32
logic to authenticate and user okay the second one is going to
5:43:39
be the supports method all right so this one is going to be check whether
5:43:47
or check if the the authentication
5:43:54
authentication type that user wants to
5:44:00
authenticate with let's say with finger with a fingerprint or pest cam or thumb impression
5:44:08
or you know whatever otp or your by giving a username password there may
5:44:13
be so many authentication provided right so this authentication is gonna be support the
5:44:19
form-based authentication right so i will just check whether the authentication type that the user want
5:44:24
to authenticate with supports or not okay don't don't get confused with all these things
5:44:30
i'm gonna explain a little then it will be so much easier for you all right guys one more time before you
5:44:35
get into the topic okay so any authentication provider that you are writing
5:44:41
okay you can have multiple authentication provider which can work with multiple authentication type
5:44:47
and when i say authentication type that does mean that whether the user want to authenticate by
5:44:53
using a otp or by using the username password or by using the thumb impression or by
5:44:58
using his space right so right now i'm writing the authentication provider which can handle a form authentication
5:45:05
type for an example whenever someone is trying to login through a form this particular authentication provider
5:45:11
will help him to log in the login through the form and that logic that
5:45:16
how the user will be authenticate himself by using the form for an example by reading his username
5:45:21
password creating authentication token and things like that we'll be doing that inside this authenticate method so
5:45:28
inside the authenticate method we'll be writing all our logic to authenticate the user while he will be submitting his form by
5:45:35
using the username and password well but this authentication logic that will
5:45:41
be writing inside this particular method that will be specific to authenticate an
5:45:46
user whenever he is trying to authenticate himself by giving his or her username and password okay
5:45:53
and this authentication only is going to be support to someone who will be trying to authenticate himself through the
5:45:59
username and password and how come we will know when we have to execute this particular method and how come we will know
5:46:06
that the logic that we have written here which is going to be specific for a form authentication when we should
5:46:13
run this particular logic well we should run this particular logic we should be running the logic that will
5:46:19
be writing here in a particular time when someone is trying to authenticate by giving his username and password and
5:46:26
the way we'll be identifying that by using the supports method i think this is the something that i have already
5:46:31
covered in my previous lessons so you have to remember the supports method is going to do what
5:46:36
so the authentication manager basically calls your authentication provider we have spoke about it earlier
5:46:42
so your authentication manager is going to call all your authentication providers supports method
5:46:48
to check whether that authentication is supported or not for an example as i said we can have
5:46:55
many authentication provider for an example this one is for form authentication we can have
5:47:00
otp authentication we can have facecam authentication provider we can have thumb impression authentication provider
5:47:06
and all the providers will have a supports method let's say someone is trying to authenticate himself by giving the
5:47:12
username and password at that time all the providers how many providers that we have
5:47:18
all the provider supports method will be called by the authentication manager and authentication manager is gonna run a
5:47:24
check that okay so how authentication manager will know this particular authentication provider
5:47:30
can handle the the uh you know incoming authentication request which the user is doing by
5:47:36
giving a username and password the way it is gonna know that this logic is going to be supported
5:47:42
and this logic can handle or can authenticate the user request by running the supports
5:47:48
method so here whenever someone is trying to authenticate himself by giving the
5:47:53
username and password this authentication provider which is my custom form authentication provider
5:47:59
this authentication provider will return true okay it will say that well i do support
5:48:06
the authentication type that the user want to authenticate with so right now the
5:48:12
support method will tell that my custom form authentication provider will help you
5:48:17
to authenticate the user through the username and password because those logic will be writing here so once the
5:48:24
supports method returns true authentication manager is going to run this authenticate method
5:48:29
okay this is the authenticate method that we have this year so this is the authentication provider authentication
5:48:34
provider will be get called by the authentication manager that we have discussed previously so authentication manager which is
5:48:40
basically your provider manager will call the authenticate method this authenticate method
5:48:46
and will run the logic that we will be writing here okay and here we will only write the
5:48:51
logic to authenticate the user by getting his form input which is username and password
5:48:57
and we'll be writing our logic just right here so make sure the supports method is very very important the supports
5:49:04
method whenever it returns true at that time only the authenticate method will be executed
5:49:10
and let's say right now the uh the user is trying to authenticate himself
5:49:15
by using a thumb impression if he is giving the thumb impression this supports method will return false
5:49:21
because this supports method belongs to my custom form authentication provider
5:49:27
and this provider that we are writing to handle the form based authentication and it cannot
5:49:32
support the home impression authentication type so that's why the supports method will say no i cannot handle if someone is trying
5:49:39
to you know authenticate himself by using a thumb impression so this is gonna return false and if this is gonna return false
5:49:45
authentication manager will never call this authenticate method this authenticates method will never
5:49:51
get execute because here we'll be writing the logic for our form-based authentication it cannot
5:49:56
support the thumb impression-based authentication or facecam based authentication or otp best
5:50:01
authentication it cannot support it so that's how the supports method and this authenticate method works so you
5:50:08
have to remember the authentication manager is gonna use your authentication provider to authenticate an user the way it is
5:50:15
going to check the authentication type is going to be supported by this provider or not the manager is going to call the
5:50:21
supports method if the supports method return true at that time only the given provider authenticate method will be called by
5:50:27
the manager or in simple what this particular method will be get called and the logic that you'll be writing
5:50:33
here will be invoked hopefully it's making sense i just uh i was just editing and i
5:50:38
thought okay let's give a little bit of intro about this and then you can carry on with the session well right now let's carry on
5:50:45
with the session and hope you guys are doing uh good and you are understanding the thing let's continue okay so now here we'll be
5:50:52
writing our authentication logic previously if you remember the dow authentication
5:50:57
what is the interface name used to have that used to be the authentication
5:51:02
provider if you remember here previously dow authentication provider used to use user detail service
5:51:08
here we write we here we used to write our authentication logic and the password encoder was used by the
5:51:15
user digital service and the user detail service only used to authenticate a particular user
5:51:21
but right now as you will be omitting all these things as the dow authentication provider will go away will bring in a new authentication
5:51:28
provider which is going to be my custom form authentication provider here we have to write this authenticate
5:51:34
method and in this authenticate method right now we do not want any user data service to
5:51:40
be get call let's say i don't want to be tied up with the spring security framework
5:51:45
i want to write the logic here itself here inside this method itself okay then how i'll be doing that very
5:51:51
simple so first of all you remember if i'll go there um
5:51:57
okay now the first thing here what i need to do here this authenticate
5:52:04
method will be returning an authentication object okay so first tell me this provider
5:52:11
who will call this provider anybody can explain i mean answer this will call the custom authentication i
5:52:18
have a typo here custom home authentication provider we'll call this authentication provider
5:52:23
guys if you remember yes authentication manager will call the
5:52:29
authentication provider you can see that authentication manager will call the authentication provider okay
5:52:35
now authentication manager will call the authentication provider and it will give a authentication object
5:52:43
manager will give authentication object to the authentication provider what is this authentication object from
5:52:48
where it will be coming from when the user will try to submit a request the filter will convert the http request
5:52:56
to an authentication object and i mean right now whatever the user is providing
5:53:01
that's in the form he's providing username password whatever those talk will be there inside this
5:53:06
object so what is this object authentication now this object will come to here then manager will con transport it to
5:53:13
here now the authentication provider will get the authentication object now inside the authentication object
5:53:19
will have all the authentication detail of the user now we can take this object take
5:53:24
the value from this object and can search like okay the user is saying that his username is this his password is
5:53:31
this so do we have all these things in our database do we have his username do we
5:53:37
have his password inside the database so basically right now what i mean to say that
5:53:43
if i'll go to my sds so now here the authenticate method that
5:53:49
we have right now here we'll be getting the authentication object and i told you authentication object will have the
5:53:56
details of the user so basically you can get the authorities that the user has
5:54:01
the credential of the user that means the you password of the user the details about the user the username
5:54:08
of the user okay you can get whole lot of uh you know information just like whether the user is
5:54:14
authenticated or not all these things right here so now the thing is that do you remember
5:54:20
the implementation class of authentication this is an interface right what is the implementation class of the
5:54:25
authentication where is my slide
5:54:30
exactly username password authentication token we have talked about this last time authentication implementation
5:54:37
is username password authentication token so right now look at that particular method go there
5:54:42
go back to your authentication provider so now you are in the authentication provider
5:54:48
okay now here your goal is this authenticate method inside this here is the user details
5:54:55
whatever user is giving in that form in that login form that you used to get right i cannot run it but you can
5:55:02
imagine that login form that we supposed to use right now when we run our server
5:55:08
we got a login form right in that login form someone will enter the username and password those details you will get here
5:55:15
that details will become layer by layer and will reach here now from that from this authentication
5:55:21
right now you can get the what is that credential okay
5:55:26
credential is gonna be the uh object type i can convert it to tostring and this is
5:55:33
gonna be my password so string password this is gonna be the
5:55:38
user password whatever he is entering in the form so just like that how will be getting
5:55:43
the username so i'll just do string username is equal to authentication
5:55:52
authentication is this object here i'll be getting whatever is entering in the screen in his workpiece i'll be getting those
5:55:58
data here with this object so authentication dot get username or gate
5:56:04
name so i got the username and password right now now i can validate this username and
5:56:10
password if the username and password that user is trying to entering from the form okay if i do
5:56:18
have that in my database if i in my database if i do have that if you remember
5:56:24
if i will go to my sql server where is that till now we are on the
5:56:31
same page guys or you are missing something
5:56:37
guys no confusion so far yes are clear okay so now i
5:56:44
am i'm a bit worried today because i cannot show you the form because it will be easier if i'll show
5:56:50
you the ui as well but anyhow uh you can you can imagine that there is arbitrary form
5:56:57
i know you have seen that for the complete month of february so you can remember my login
5:57:03
form so basically here is my password and here is my username
5:57:08
so now let's say in the in the login form let's say there is a login form in that login form the user is entering
5:57:16
something as uh yosh and the password is entering let's say yosh one two three
5:57:24
four five then i have to look for this user yes that whether that user
5:57:31
is there inside the system or not in my database or not where is my database
5:57:37
so here um let me move it to here okay so here do i
5:57:44
have yes obviously we don't have any row here for
5:57:49
yosh then obviously this guy is hacking we don't have any user called yes then
5:57:54
obviously this is this is this this request should not be authenticated i should not allow this user
5:58:00
to go into my database oh sorry to go into my system to go into my application if someone is giving a b and
5:58:08
let's say a b and password is ob 1 three is it a valid request okay then
5:58:13
the username he is trying to give how i'm passing the username from this authentication object okay the username he's giving is a v the
5:58:21
password is giving us a v123 okay let's go into the database and check okay the user name is avi
5:58:27
the password is obvi one two three four five six then that's the wrong password someone is trying to fake it
5:58:33
then obviously this is also not a valid request are you getting it so now what we need
5:58:39
to do with this much of information that we are getting from the user so from the user i'm getting the
5:58:45
username and password with this much of information we have to validate whether the user is correct uh user is
5:58:52
giving the correct credential or not if yes if he is giving the correct credential
5:58:58
and if that user is exist in our database then we have to authenticate the user
5:59:03
and obviously this authenticate method will need will be needing a authentication object
5:59:09
so obviously with this kind of details that we are getting the username and password we have to authenticate the user by the
5:59:16
help of this username and password and if the user is basically exist in our system with a valid credential
5:59:22
then we can also give him the authority like okay this user can access this this user can i mean has an admin
5:59:29
role if you remember avilas right now is an admin so i'll give his role to him
5:59:34
okay pretty simple so now basically first thing is that how i will be the first job here is that
5:59:43
to check whether the user exists in our database or not i have to do a db call and if you guys
5:59:48
remember i have created something called
5:59:53
um customer dao okay i got a method here called find
5:59:59
customer by customer name it will go to the implementation then basically
6:00:04
here i am doing a select query if you remember select star from customers where username is something
6:00:11
then i can basically use this particular method i can pass in the username and it will get me
6:00:17
get me the username you know what guys this particular query sometime will this particular
6:00:23
method will cause problems sometime this is not a good practice okay i'll just tell you when it
6:00:28
will cause problem but it i mean this can cause the exception for you okay i'll just tell you instead of the
6:00:35
quality for object we could have used query but anyhow right now we have written a method and this method is going to help
6:00:40
us to get a customer back okay so let's use this particular method then
6:00:45
let's uh close everything right now let me minimize everything so inside the
6:00:51
authentication method right now i need to look for this username right now the goal here is
6:00:56
look inside your database if the given user
6:01:04
is exist okay so right now we have to look inside a
6:01:10
database with this username so obviously what i'll be doing i have a dow already
6:01:15
what is that dow uh what is the doubts customer doubt right customer dio
6:01:23
customer diao and i'll be auto wedding it auto wed i'll make it private
6:01:32
control s and basically what i'll be doing with this customer dio customer do
6:01:40
dot dot what is that find customer by customer name okay now
6:01:47
obviously i got the username whatever he has entered in the screen that username i have captured here right
6:01:52
so i can copy this paste it here i will find the customer now i'll say basically
6:02:00
i'll get a customer object right now uh here the thing is that let me do a control shift or to have the import
6:02:07
now i'll get the customer object let's say right now imagine a valid scenario if
6:02:14
we have a username exist inside the database right now in the database we let's say
6:02:20
someone is trying to um someone is trying to log in with obi and
6:02:28
be one two three four five six this is the password okay now let's say
6:02:34
this guy obvi is right now exist in our database right i will be getting a record back i will
6:02:40
be getting a customer back so here is that customer i'll get now i will check
6:02:45
okay this guy is exist in our system but dodgy has the correct password the password that he is giving is that
6:02:53
password is correct so i have to match the password okay first of all
6:02:58
uh here i'll get the customer i can just write a condition here
6:03:04
so if um customer
6:03:10
is not equal to no then you know i have to validate his password
6:03:19
validate the user's password and else we'll just throw an
6:03:27
exception let's say throw new bad credential exception
6:03:35
or i can i can say user not found exception or bad credential exception and i can say
6:03:40
user does not does not exist sir
6:03:49
sir i have checked something like we are not going to get customer not equal to null even if user does not exist
6:03:56
exactly that's what i'm saying we had an issue here we this is going to give you an
6:04:01
exception because because this query for object method is always going to return
6:04:07
you uh something if it is not going to return you it is going to throw exception it always expect that there should be
6:04:13
always one record should be returned by this particular method if it is not going to return it is going
6:04:19
to throw exception it is not going to return null we we are going to fix it later okay yes
6:04:24
but good catch is that what you are saying yes sir yes sir yeah but yeah but i'm
6:04:32
ignoring it because i don't want to get confused later we'll fix it okay so now imagine it is going to if if
6:04:38
the customer does not have will be having null here people if
6:04:43
if we'll have null then we'll check okay if the customer is customer object is not there uh okay if the customer object is there
6:04:51
if the customer is actually there then we'll be having a validation password if the customer does not return by this call
6:04:57
then we'll throw a bad credential exception we'll fix that later just now assume that everything is working
6:05:04
fine let's not mess up with all this thing okay now we got a if condition and else condition now here validate the
6:05:11
user password so how i'll be validating the user password let's with let's say whether the password that we have inside the db
6:05:18
is actually matches with the password that the user is giving in the screen how we can match it uh
6:05:24
by using matches yes by using the password encoder matches
6:05:30
let's do that private uh sorry private
6:05:40
what is that password encoder right password encoder encoder
6:05:47
and i can do what i can do encoder
6:06:07
obviously component let's make it a component uh and uh right now we can do
6:06:13
encoder.matches right now here we have to give the raw password
6:06:18
and the encoded password the row password here only i'm getting password from the user whatever is
6:06:23
giving in the screen that password i'm capturing copy that paste it here okay now this is the
6:06:29
password what we have in the db now let's say right now whenever i'm doing this dv call it is
6:06:36
going to paste me the data and also i'll be get this password okay right now this password is not encoded
6:06:41
because i'm storing it in a clear text but imagine we'll be having a encoded password that particular thing
6:06:48
also gonna work so whatever your password encryption you are using that's gonna be fine so now
6:06:53
here what i'll do from this customer object what we paste from the db i'll do customer dot get password
6:07:01
if this matches it's gonna return me a boolean let's say matches i can say is matches
6:07:09
it's gonna be bad better is matches now if it is matches then it is gonna
6:07:15
return me true then i can say if okay if true because if true means is the
6:07:22
valid password so i can say if is matches so is match is gonna be true or false
6:07:27
if it is true then that's the valid uh valid user he has given the right
6:07:33
password so grant him or grant her
6:07:38
the right roles okay will be will be seeing that what
6:07:44
kind of roles that he has or she has and how will we sing the roles
6:07:49
we we have the roles here we'll be pacing the roles from the from the from this particular role and
6:07:54
will will grant team will grant that particular user the roles by pitching it from this customer
6:08:01
object and we'll do that particular thing if matches grant him the user roles and create a authentic or create
6:08:09
n authentication object okay and return it
6:08:19
okay and if not then i'm gonna say if not then if not matches if the
6:08:26
password is not messing if this block is not getting executed then that's the bad password right
6:08:32
so return so basically i can throw i can throw exception throw
6:08:38
and i can say what kind of exception this that is let's say throw a new bed credential exception again and the
6:08:45
message is going to be paid let's say invalid
6:08:51
password or i can i cannot say invalid password why should i tell the hacker
6:08:56
that he is giving a build password or username i can say invalid username or password so he'll be get confused
6:09:02
what i have given wrong username or password some people will say hey your password is not correct
6:09:07
your username is not correct don't give hint to the person who is trying to peck okay it will be
6:09:13
giving a hint like okay your username is correct your password is wrong then he'll be now okay okay the username
6:09:19
that i'm using is correct so let me try only with the password different combination but that's why you will be always think
6:09:26
this kind of syntax invalid username or password never say invalid password or invalid username don't give hint okay
6:09:34
cool so right now this particular block is done only we have to write this logic okay now if the password
6:09:40
matches we have to do one thing first of all here let's say if the password is matching we can just
6:09:46
return the authentication object so how what is the authentication
6:09:51
implementation you guys already know it what is that implementation
6:09:58
and possible communication username password authentication token maybe i can use the other constructor
6:10:03
that we have this guy okay so this one will have
6:10:09
three parameters right password hover over here what we have uh we have principal credential
6:10:17
and the authorities this authorities is gonna be of collection because we can have multiple authorities for a particular
6:10:23
user so first one is gonna be username so username i i already have no here copy that
6:10:29
username paste it in the first uh you know constructor second one is gonna be the
6:10:36
password copy this password and paste it just right here
6:10:42
the third one is gonna be the rule okay now the rules the roles we need to define
6:10:48
okay so uh can anybody help me to write the logic hover over here now see the third parameter what it is
6:10:54
accepting a collection of granted authority and is basically
6:10:59
looking for a collection okay so our role is this one our role is i can do customer from this
6:11:07
i here i'm doing a db call i can do customer dot get rolls okay now this is gonna be
6:11:14
it this is gonna giving me a roll string let's say roll one okay this is the role of the
6:11:20
particular user now i cannot give this roll one here this will never work
6:11:26
because it is accepting it is accepting a collection the third parameter you see is accepting
6:11:32
a collection right uh that collection it's not i'm not able to hover here because we don't have it
6:11:39
you can see string string string is undefined so it's uh how to do that you already know
6:11:44
basically i have to create a collection let's say are a list i'm
6:11:49
going to create a list of what granted authority so many time we have done it granted authority then this is going to
6:11:56
be the authorities this is going to contain all the roles equal to new arraylist and right here i
6:12:03
can say authorities sorry authorities
6:12:08
dot add and here i have to add the granted authority can anybody tell me the implementation class of granted
6:12:14
authority anyone remember the granted authority implementation
6:12:21
yes i can directly write here also right new simple granted authority then roll one
6:12:28
this is also going to work or if you are getting confused with this don't get confused i am ready to write
6:12:35
the lines of code that you want me to write i can say simple granted authority
6:12:42
authority or let's say my role or user roles
6:12:49
user role 1 is equal to new simple granted authority and here you
6:12:55
can pass the role one okay and if you don't want to do all the drama and you can basically pass this
6:13:00
user role one here okay now you will be you'll be able to add the user role one because it's a
6:13:06
simple granted authority is the type of the granted authority right now basically you can pass this one just
6:13:12
right here and this authorities you can pass it just right here now this guy will be happy okay all happy happy now if you want to
6:13:20
you know reduce the lime sub code you can directly take get rolls and you can paste it here
6:13:28
okay and also if you want to do some more now you can remove this and if you want to do more
6:13:34
simplification call this code and paste it here okay move it
6:13:43
what happened yeah okay simple piece of code now
6:13:50
if the password matches we are giving we are just getting the authorities for
6:13:56
that particular customer if you have more authorities then we can keep adding the authorities just right here we can create one more
6:14:03
like ctrl c ctrl b then we can keep pasting the authorities from the customer
6:14:08
but right now we have only one you you remember like you know we have only one authority right here
6:14:13
so it is gonna give us a string back only one string back okay so if you remember the customer
6:14:20
object if i'll go to the customer we have defined the roles as string type
6:14:25
if would have multiple roles then we would have defined it as list of string okay so now we have only one so it's a
6:14:32
string okay now i think we are done ctrl a ctrl shift f to format the code ctrl s let me and we
6:14:39
don't have this return right now no problem we are returning it here only okay
6:14:44
now you will see your custom authentication provider is ready okay now one last thing okay
6:14:53
now what is the type of authentication that you are doing is it form based otp based facecam best
6:14:59
tommy president based what is the yes
6:15:04
user okay if it is the form based authentication do do i have my server no it's not
6:15:12
booting up okay anyhow you you remember about the security filter chain right inside the
6:15:19
security filters and guys okay inside the security filters chain we got
6:15:24
one authentication filter which basically authenticate and user when the request
6:15:29
is coming from a form what is that filter name username and password authentication
6:15:35
okay username password authentication filter okay inside this i told you is this is a
6:15:42
filter and we don't have any do filter method here because the do filter method is inside
6:15:49
the abstract authentication processing filter isn't it okay here we should have do filter
6:15:56
okay inside the do filter they are calling one method called attempt authentication if we'll
6:16:01
go into that this is the method right that we have inside the username password authentication filter attempt
6:16:06
authentication you remember sometime in interview they ask also like you know if it will be a three plus guy
6:16:13
or two plus guy maybe sometime they ask like okay abstract authentication processing filter is what you can say this is a
6:16:20
abstract class which which implements filter internally see this particular class internally
6:16:26
implement generic filter and generic filter internally implement filter so these are some classes that spring
6:16:33
people has created we don't have to think much if you don't worry you can do control safety right now you can directly go to
6:16:39
username password authentication filter and you can directly look for attempt authentication method
6:16:45
okay now here inside this method i told you they are converting your http request
6:16:51
the i mean you know whatever the request comes to your server they are basically the http
6:16:56
request those requests and response from those they are basically getting the username and password
6:17:02
and with those username and password they are creating a username password authentication token
6:17:07
okay so now what kind of authentication they are trying to do they are trying to do a username
6:17:14
password authentication token this is the authentication type when someone is trying to login
6:17:20
through the form this is the object which is getting created and this object is getting past auth
6:17:26
request this is basically my uh authentication object this object is getting passed
6:17:32
layer by layer i told you know if you see that particular diagram here this object is basically
6:17:40
right now authentication filter this this will be your http request that request will be
6:17:46
converted to authentication object now authentication object will be passed from filter to the manager then
6:17:53
manager to the provider okay now from filter to manager it will be it will be converted
6:18:00
so it will be going here so now you can see it will go down they
6:18:05
are doing this dot authentication manager dot authenticate and this request this auth request only they are passing
6:18:11
here right so it will go to the manager layer like authentication manager layer right
6:18:17
okay so anyhow why i'm telling you all this thing i'm just trying to tell you that this is the object which is gonna come to you
6:18:23
okay and this object they are creating when username password authentication filter when it will be coming into the
6:18:30
picture when someone is going to enter the username and password inside a form
6:18:35
okay clear now this okay keeping into that consideration right
6:18:40
now the flow should come to here my my custom authentication provider
6:18:46
now this is the provider that i am writing and this is the authentication method or authenticate method that i am
6:18:51
writing to authenticate an user when the flow is comes through a form but i told you know we can have
6:18:58
multiple authentication provider okay maybe i can create few more right here
6:19:04
inside this particular provider's package i can create five more authentication provider like otp authentication provider
6:19:10
like you know let's say pescam authentication provider thumb impression authentication provider i can have many
6:19:16
providers right but how can i track like the user is using which kind of
6:19:22
authentication provider because right now you know right when the form based login is on
6:19:28
action this is the provider which is getting used username password authentication filter
6:19:33
inside the username password authentication filter we have the username password authentication token
6:19:40
right so now the username password authentication token will come to the authentication provider
6:19:46
now here inside the supports method right now what i can do okay here the authentication type i'll
6:19:52
get i'll do ctrl c control v this is gonna be the authentication type like someone is trying to do form-based
6:19:58
authentication then obviously username password authentication token will come here so i'm gonna just check
6:20:03
okay authentication dot equals and here i can say
6:20:08
this should be match with here what kind of authentication i'm doing inside this provider i am doing username password
6:20:15
authentication token right ctrl c and i can do control v dot
6:20:20
class this is how i'm gonna check because right now this provider will be called
6:20:26
from the filter only right the filter is only going to call that particular provider come there
6:20:32
now authentication filter only from here only the flow will come to here right from here only the flow will come to
6:20:37
here now this guy is creating what kind of object if he this guy the guy is trying to
6:20:44
authenticate if he's trying to log in with a form obviously which filter will come in the
6:20:49
action i mean a username password authentication filter will come into the action and there what kind of object we are
6:20:55
creating username password authentication token object we are creating all right guys so sorry for another
6:21:01
interruption i believe that before you guys go forward i'm going to give you a little bit of
6:21:06
idea of the spring security internals and how basically this authentication provider is going to be called by the
6:21:12
authentication manager and that thing i want to highlight here before you guys go forward okay so right now i'm gonna give
6:21:21
you a little bit of details and maybe you're gonna see the same thing uh you know uh right in the sessions
6:21:26
because right now as i said i'm recording these videos while editing because i i think that
6:21:32
there is a and i need to fill in that particular gif so that you know you guys can understand things pretty easily
6:21:38
okay so right now let's go for uh our username password authentication filter
6:21:45
okay i have to do a control shift t and let's go to username password authentication filter
6:21:51
well you know that whenever someone is going to submit the form the flow will go to username password authentication filter
6:21:58
and inside the authentication filter we have a method we have spoke about it so many times as of now
6:22:03
called attempt authentication which is gonna return a authentication object back
6:22:08
and this is gonna be a valid authentication token or a valid authentication object that
6:22:14
you know spring security will uh you know use to uh to track a valid user or a valid authentication or a
6:22:21
valid you know authentication request i mean if you if you are successfully authenticated this will
6:22:28
return you a valid authentication token okay but this username password authentication filter this guy
6:22:34
this actually doesn't do the logic okay it basically does what as i said is basically you know from the
6:22:40
request is gonna get the username and password and it's basically create a authentication token for me
6:22:46
right and this is basically the authentication object that basically is creating called username password authentication
6:22:52
token by passing in the username and password and the token is building is gonna pass this token to the
6:22:59
authenticate method of the authentication manager you know that authentication manager got a
6:23:04
authenticate method and this authenticate method is also going to you know give the authentication object back
6:23:10
and that object basically you know this particular attempt authentication method is returning because this guy will
6:23:16
return a valid authentication object but right now it is not validating anything it is basically creating a
6:23:23
token just right here username password authentication token and this token it is gonna forward to the authenticate
6:23:29
method of the authentication manager as i have told you before now the author request is going to the
6:23:35
authenticate method of the authentication manager and that guy will talk about then you know that guy will be taking
6:23:42
the responsibility how basically this auth request or this authentication token will be
6:23:47
validated now if i'll do an open implementation to this authenticate method you know that
6:23:54
authentication manager has so many implementation one implementation is provider manager
6:23:59
if i'll be going back to that right now i'm here in the authenticate method of the provider manager which is
6:24:04
basically implementation of authentication manager right now what is basically happening inside the provider
6:24:10
manager let's check this out well you know there are so many things happening just look at the things that i'm trying
6:24:17
to show you this right now now here first we'll get the authentication token which is basically
6:24:23
sent by the filter and we'll accept the authentication token just right here and right after that what we are doing
6:24:30
we are getting the authentication dot get class and what does it is going to be
6:24:36
okay so can i use my you know my drawing board because i want to show
6:24:42
you a few things and let me activate my drawing mode so that you know i can just draw
6:24:49
something and can make the things easy for you all right so right now as you can see i'm inside my provider manager
6:24:54
which is basically my authentication manager implementation and right now we got a authenticate
6:25:00
method right now inside this authenticate method what we are doing first in the first
6:25:05
line you can just see this right here maybe i can just activate my pain mode and you can just
6:25:10
see right here look at this guy what do you think this particular get class is gonna get you right only see this particular line
6:25:17
number 181 okay so right now this particular guy will get you a class okay which kind of class that's
6:25:24
gonna get you that's gonna get you a class which is basically a type of authentication you can see this particular
6:25:30
two test this particular variable can only hold the object which basically extends to
6:25:35
authentication and of course yes right now we are accepting the authentication object just right right here
6:25:42
and what kind of what kind of authentication type it is that is basically our username password
6:25:49
username password authentication token right so that object only
6:25:56
that particular type of authentication only right now we are doing here so the type of the authentication that
6:26:01
we got here is username password authentication token okay i'm just using my shorthand here so
6:26:07
this to test will contains the username password authentication token object right now forget about this line they
6:26:13
are setting some null no no i really don't care about this right now look at this
6:26:18
okay so right now you can see we have a bunch of providers we are having a for
6:26:24
loop here okay we are having a for loop here now this for loop is doing what
6:26:29
it is getting all the providers this get providers is basically going to get you the list of providers i'm gonna show you
6:26:36
right now uh in a minute but right now you can think like this get providers get providers you can understand from
6:26:43
the name it's gonna get you a lot of different providers for an example otp provider face cam
6:26:50
provider okay for example in a thumb impression provider
6:26:56
maybe my custom okay the one that we are creating this
6:27:03
one that we have created right now right my custom authentication provider
6:27:08
right now this particular thing also will come my custom pom because here we are basically trying
6:27:14
to authenticate the user when he's submitting the form best authentication whenever he's trying to do a form-based
6:27:20
authentication like you know otp fast game thumb just like we have one work called mind custom poem uh you
6:27:26
know authentication let's say authentication i think you can understand this is the class that we have just developed
6:27:32
so we'll get all those providers just right here in case these all the things that exist right now in
6:27:38
our case only this particular provider we have so what this particular for loop basically gonna do it's gonna
6:27:44
get you all the providers that you have and right now you can see it's gonna get you the provider one by
6:27:51
one okay so right now let's say you got the provider called otp provider okay you
6:27:56
got you i mean this is a list right this is a list one two three let's say four elements are
6:28:02
there or four objects are there right now from the get provider from from all the providers first
6:28:07
the authenticate method of the manager is basically trying to get one provider what provider imagine this is otp
6:28:13
provider now it is doing something it is doing provider dot support to test what does it mean
6:28:20
understand this if clause look at this if clause think about your uh core java concept right
6:28:25
so it is doing provider dot support okay just this line one line number one okay
6:28:30
think about the conditions that they have written here provider dot supports to test okay the two test is what to
6:28:38
test right now here only we got two tests okay this two test is what we got it here and the two tests
6:28:45
basically contains username uh password authentication token it is containing their authentication object
6:28:51
so right now it is saying that okay you got a provider right here let's say the first provider you got here is otp
6:28:57
now right now whether the otp provider supports the to test right now the otp provider will say well
6:29:05
i cannot support the username password authentication token i cannot basically support this kind of authentication right now
6:29:12
the support method will return what it is going to return you false provider dot supports up to test
6:29:18
obviously the otp provider will say well i will not be able to support you man and at the time it is going to be
6:29:23
returning false and we're giving a not sign just right here so it's gonna be true so the complete if statement is
6:29:29
gonna be true for the otp authentication provider and if it is true it will come
6:29:35
into the if clause right it is gonna come to here to continue and what do you mean by in
6:29:40
continuing core java do you guys remember right you guys remember core java i believe
6:29:45
you can understand what you mean by continue continue means right now if the flow will come to here
6:29:51
okay inside the if clause it is saying that okay right now this otp is not supported
6:29:58
by uh you know this uh this particular authentication type it cannot support username password authentication type
6:30:04
this otp provider cannot support that so continue it so continue the loop that means all
6:30:09
the logics that we have written here skip this okay whenever you are going to write continue that means
6:30:15
this logic will not be executed and the loop will be continued to the next
6:30:20
next step right now all these logics will be skipped and it will be continued then the next
6:30:25
particular provider will be picked from the get providers it will be coming to this particular point and it will be picking off pescam
6:30:31
provider right now okay now it is going to be scam provider now it is going to say provider dot supports
6:30:37
up to test now provider which kind of provider will have let's say this is our current provider face cam provider
6:30:44
now face cam provider dot support up to test to test is what to test we
6:30:50
got it here which is username password authentication token so right now the facecam provider
6:30:55
does it support the username password authentication token the passcam provider will say no i
6:31:00
cannot support it so basically this is gonna be return you false now you can you are making it you know
6:31:07
you are making it a not so it will be true false will be true it will be going into the if clause and the
6:31:13
if clause is saying continue because this particular provider cannot help us to authenticate
6:31:18
this type of authentication token so you know just continue so right now again you know the the loop
6:31:25
will be skipped this particular logic will not be executed and the flow will go to the next provider it's thumb impression provider
6:31:32
and obviously thumb impression provider supports method also cannot you know support this kind of
6:31:38
authentication username password authentication token so tom impression will also say no i cannot handle it so this is also
6:31:44
gone out of our list now whenever it will come to my custom you know form authentication provider
6:31:51
which is this one and inside this support method if you guys remember if i will go to that if i will come out
6:31:57
of my you know if i'll be clean everything and if i'll be coming
6:32:04
out of this particular mode and it will be going to here if you guys remember so
6:32:09
there are some core modifications that i have done and maybe you you're gonna see all these things in your future lessons
6:32:15
that you'll be learning right now because i am recording this particular thing after after you know many months of the
6:32:22
recording as i have told you before okay so right now this my custom form
6:32:27
authentication provider basically supports what kind of authentication type username password authentication token
6:32:34
now this particular guy this particular provider basically supports this kind of
6:32:40
authentication token and right now the provider manager is going to do what now here what is going to happen
6:32:47
so let me again activate my pen mode so now we can see at last let's say from
6:32:54
the provider right here it will get this particular provider called my
6:33:00
form authentication provider now that provider will come into this now again the support method will be
6:33:05
executed provider the support of two tests to test to test value will be what i have told you this value will be
6:33:11
user name password authentication token right now the two test value is
6:33:17
this one username password authentication token now it is gonna run this provider the support up to test
6:33:23
well the provider right now our current provider will be this one my custom authentication provider now that guy
6:33:30
will say well i will be able to support uh this particular object to test which is
6:33:36
username password authentication token right now this is going to return you true right
6:33:41
and this this uh you know not not option will do what it will make it false so this if clause
6:33:46
will be skipped right it will not go into the if clause it won't be execute this continue so it will come out of the if block and
6:33:53
it will come to the next line so we really don't care about the next line is basically checking whether
6:33:58
the debug is true or not so that it can lock something we really don't care about that but think about this right now it you
6:34:05
see about this thing now you can do what it is basically doing provider which is a current
6:34:10
provider that we are getting from the for loop so from the right now imagine the current provider in the for loop is
6:34:17
my custom form authentication provider so it's gonna do my custom authentication provider my
6:34:23
custom form authentication provider this guy dot authenticate right now it supports this kind of authentication
6:34:30
token right now it is gonna do what now provider dot authenticate it's gonna call the
6:34:36
authenticate method of you know authentication provider which is your my custom authentication
6:34:42
provider by passing in the token that we are getting here i mean the the object that we're getting here right
6:34:48
the authentication object we're getting here which is the type of username password authentication token
6:34:53
now this object it is basically passing this right here to your authenticate method and it is
6:34:58
calling your provider which is basically your custom provider that you have created which is my inform authentication
6:35:04
provider and right now that provider authentic authenticate method or authenticate method is doing what
6:35:10
you guys remember that right you guys know that just now you have developed so you know that right now this result
6:35:17
will do what you'll just get a you'll just get a what you will get a authentication token
6:35:22
object you will get a authentication username username password authentication token object you
6:35:30
are returning in case of a valid in case of a valid authentication you understand what i'm
6:35:38
trying to say all right now if i'm gonna if i'm gonna remove everything
6:35:43
in this authentication this authentication object is given by your filter to your
6:35:48
manager till now the authentication object that you will have it will it will have the username and password
6:35:55
but you don't know whether this username and passwords are valid but now you are making a call to the
6:36:01
provider to your provider your your authentication provider authenticate method an authentication
6:36:07
provider authenticate method will help you to validate the thing okay so if i will be a resume from this
6:36:13
particular mode and if i'll be going to this authentication provider and you know that right now here you have written the
6:36:20
logic to you know to to get the customer from the customer database once you find the
6:36:26
customer you are seeing that whether his password is correct or not and based on the password once the
6:36:32
password is matches you are giving all kind of authority to him all the authority to him and at last
6:36:38
everything once everything is successful if the username and password is matching you are returning a username
6:36:44
password authentication token as i said there is a slight little bit of code changes and that will be doing
6:36:49
in the following lesson but right now here you you here you can understand if the password is matching encoder that matches it is
6:36:56
returning us the valid password and if the password is matches then we are granting him the roles
6:37:02
that he can be using for our website and at last we are returning him a token that's
6:37:08
called username password authentication token the same object only you are returning the same authentication object
6:37:13
only we are returning right so now this particular data username password authentication token
6:37:19
this guy this object we are creating which is a valid authentication token line number 57 you guys can see now this object will
6:37:27
be returned to this guy where is my manager because my manager is called the
6:37:32
provider right so it will go back to the manager so in this particular line only your provider manager your provider
6:37:39
manager is calling your you know provider your authentication provider
6:37:44
authenticate method by passing in the authentication object and it is returning a valid authentication object
6:37:50
now this will this result will be the valid authentication object and it will be doing some other
6:37:55
thing after that we'll be coming back to that later once you get the valid authentication object just right now it will be giving
6:38:01
back that particular object just right here it will be returning that object just right here now that object will be go back to your
6:38:06
password authentication filter now that object will be returned anyhow we we are returning that object just right
6:38:13
here right our manager will return the valid authenticate object by calling the authenticate
6:38:18
method of our authentication manager because our authentication manager authenticate method internally we'll call the provider
6:38:24
manager authenticate method and will return a valid authentication token and that authentication token will
6:38:29
be again go back to our username password authentication filter now this particular object will be
6:38:36
returned by our attempt authentication method and our attempt authentication method of our username password authentication
6:38:42
filter will return also authentication object back right and this is going to be our valid
6:38:47
authentication object right now i think this thing is making sense to you and right now we will be running this
6:38:56
in a minute okay we'll be running all these things in a minute and we'll be debugging this same thing
6:39:01
as well so right now i'm gonna do what i'm gonna you know i'm gonna stop this recording
6:39:07
and you please continue with this particular video and maybe after some time i'll be just debugging the same code and will be
6:39:13
showing you the flow
6:39:22
now this guy is creating what kind of object the guy is trying to authenticate if he's trying
6:39:27
to log in with a form obviously which filter will come in the action i mean
6:39:32
a username password authentication filter will come into the action and there what kind of object we are creating username password
6:39:38
authentication token object we are creating let's say someone is going to try someone is trying to login with otp
6:39:45
now the flow will not come to the username password authentication uh filter uh the flow will go to less than
6:39:51
otp authentication filter let's say one more filter i'll create and maybe i'll i'll create another
6:39:57
authentication object let me go there maybe i can create
6:40:02
authentication object i can go to dto just for sample i can create new class not project and
6:40:09
here i can create like otp authentication filter
6:40:14
sorry otp authentication just like username password authentication token i can create a otp authentication token
6:40:21
this is gonna add an interface uh what is that interface authentication or something
6:40:26
what is that root interface authentication this one let's say i got something just like this authentication token this is otp
6:40:33
authentication token right now if i'll be creating one more provider imagine let's say ctrl c ctrl v
6:40:39
here now let's say this is gonna be otp authentication provider
6:40:44
or otp authentication provider and here i
6:40:52
imagine like this particular provider in that case now here i don't have all these things
6:40:57
let me remove all these things and also let me remove all this logic right now we don't have this logic this
6:41:03
logic is for our other provider right now here okay it's gonna return null
6:41:08
let me say now here it is gonna return basically not null it is gonna return what new otp authentication
6:41:17
token okay in the other class the one the other class that i have created my custom home
6:41:23
authentication provider this is also my custom provider i have created this one when someone is going to give username
6:41:30
and password using the authenticate method i'm gonna authenticate him and at last i'm gonna return him a
6:41:37
authentication object and this authentication object is gonna be username password authentication token
6:41:42
okay this will be only be used when when the type of the authentication when the
6:41:49
user is trying to authenticate using the username password authentication token
6:41:54
where from this particular object is coming from from the filter only from the filter only we are initializing and
6:41:59
passing it layer by layer right and just like that when this particular provider will be get into the
6:42:05
action otp authentication provider this guy when basically we'll have one more filter
6:42:12
maybe in the filter i can go and imagine i can create a filter class
6:42:18
and let's say otp filter okay and this is gonna
6:42:26
i'm gonna add a um you know filter through this java dot extra servlet finish
6:42:32
one more filter inside the do filter imagine they are basically creating what you know if you if you'll
6:42:39
follow the exact pattern of username password authentication filter
6:42:44
if i'll go to the framework class control sub t username password authentication filter
6:42:49
here they have they are you know extends to abstract authentication processing filter right then i can go here instead
6:42:57
of implementing filter i can extend to their class only just for an example so that this is
6:43:03
going to give you more clarity you can watch it for two or three times if you are getting confused
6:43:08
and surely this is gonna help and otp filter extends and let's say what is that filter object
6:43:15
uh abstract authentication field or abstract
6:43:20
processing authentication filter or something are you guys seeing that particular class abstract authentication processing
6:43:26
filter override that to method okay add a constructor and
6:43:31
override that to method okay now attempt authentication it is going to return an
6:43:36
authentication here i can create otp authentication the class that i have created let's say return um okay
6:43:44
new otp authentication token and i can pass this to the manager
6:43:50
authentication manager right the way that other class is doing the way this class is doing or the otp
6:43:57
authentication okay username password authentication filter here also at last they are doing what
6:44:03
at last they are doing this dot get authentication manager dot authenticate they are calling the
6:44:08
authenticate of method of the authentication manager and they're passing the auth request the same thing i can do in the filter
6:44:14
let's say i can do this dot authentication manager let's say
6:44:22
a 10k manager get authentication manager dot authenticate method and pass the
6:44:28
authentication object let's say i can pass i can create a otp authentication object
6:44:34
otp authentication token token is equal to new otp authentication token
6:44:42
i'm not writing any logic i'm just making you realize that we can do it this token i can pass it just right here
6:44:49
okay now maybe we will get the otp from the request we can take the otp and then we can pass it to the
6:44:55
authenticate method the authentication manager is right now push that particular token to the otp authentication provider
6:45:03
now here we can write our logic right here write your
6:45:11
logic to validate the otp given by the
6:45:18
user and from where you'll get that otp from here right from here only you'll be get that
6:45:23
otp now you just try to validate it and now here it should be this particular provider should be called
6:45:29
when when the user is trying to do a otp authentication token.class
6:45:35
whenever he is trying to authenticate himself with otp this particular supports method will be called then you will be knowing that
6:45:41
okay he he tries to authenticate with otp then you know run this particular method and
6:45:47
return this particular token right now otp by through otp only he'll
6:45:52
be verified okay so this is the simple kind of prototype i have created right now this
6:45:58
is this is just for your understanding so i'll be deleting all these things just because you'll think like okay when
6:46:04
the otp how the otp filter will be called then just because that only i have created right so is it making sense so far
6:46:11
what i'm trying to do or you are getting confused yes yes sir
6:46:18
but i think need to practice first listen we can say we are understanding this okay so where
6:46:26
basically you started getting confused yes it is not about confusion it is
6:46:32
about to understand the flow basically exactly so this particular flow we have spoke about
6:46:39
last time so this is the last one that i have told you just to give you an example if you want to completely ignore it also you
6:46:45
can ignore it as job now we have just created one one provider
6:46:50
that is your custom my custom authentication provided or
6:46:55
java now here the logic whatever i have written maybe you will have a question like okay
6:47:01
why obvious is written username password authentication token okay because that can be multiple
6:47:07
authentication channel right that someone can authenticate using otp
6:47:13
someone can authenticate using something else using face cam and term operation for those things you'll be have you'll
6:47:20
have a different filter okay and the filter will send that particular object and for with that only
6:47:25
you will be able to check okay what are the what is the filter got called accordingly that particular token
6:47:31
got generated and you'll be just checking that okay with which kind of token is coming okay if the token matches
6:47:37
then just go there and run the code okay here our token will match for this
6:47:43
one my custom authentication provider because first initially the request is going to
6:47:49
hit whom the request is going to hit our filter which is that particular filter username password
6:47:56
authentication filter and here only if you are gonna see we are generating a username password
6:48:04
authentication token object now that object will come to our provider now in our provider
6:48:10
right now from this authentication will be passing all the details and will be validating it and basically
6:48:16
here first the supports method will run if it will be returning true at that time only the provider in this
6:48:24
authenticate method will be running okay if it will return false then obviously obviously this one will
6:48:29
not run okay okay so i know it needs a little bit of practicing but how much you get from all
6:48:35
these things so i just went so fast or you want me to cover it one more time that's also fine
6:48:41
yes guys now the code will run for sure okay now this is the particular provider
6:48:48
which will be executed right now okay we don't have to worry about you know the other stuff
6:48:56
is it making sense guys yes yes sir i just want to hear from
6:49:02
everyone tell me some honest opinion otherwise in monday i'll cover this again everyone
6:49:10
yes yes i have to practice it okay
6:49:18
okay uh the lip you were there or you left no i'm there i'm good
6:49:25
okay you got everything what i told you yeah yeah okay perfect so now we just have to run
6:49:33
it okay we can run it uh i can run it uh next week because my um obviously my system is not
6:49:40
functioning and we are in the end of the call or yes if you want to run it i can push you the
6:49:45
code or we can run it on wednesday itself sorry in tuesday itself i'm gonna
6:49:50
you know tell about tell more about this maybe one more time i'll just create one more authentication provider
6:49:55
and we'll run it okay anyhow i don't know if i have messed it up but
6:50:02
i hope so you guys understand just go ahead and do a practice and just let me know if you don't understand it
6:50:08
and then i'll just uh write the code again just to make you understand okay don't worry about it cool
6:50:15
so yeah any other questions guys no sir i don't have any question looks like i
6:50:21
have confused mediocre so almost confused with this do i i don't know no no it is something
6:50:28
like we have to practice just to completely understand it yes of course yes and obviously the
6:50:34
previous stop whatever i told if you have not practiced this will not make sense this will make so much sense
6:50:41
if you have practiced it already whatever i told previously isn't it
6:50:47
this is a mask okay okay no problem no problem i'll just
6:50:54
make a note of it you guys go ahead and do a practice
6:51:10
[Music]
6:51:17
[Applause] [Music]
Ep-20 - The spring security flow of execution with debugging
6:51:54
we can try login right now before that we'll do one thing we will go to our config class we'll go
6:52:01
to the security config and here inside the configure method right now we can comment this
6:52:07
line we are not going to use the user data service right now we'll be going to do the authentication
6:52:14
by using the provider so i can do my provider name is what my custom form authentication provider so i can do
6:52:21
my custom form authentication provider let's say custom auth provider
6:52:29
auth provider and i'll do auto wired because i i need that object and make sure that
6:52:36
you've already got a add component annotation before this particular class now i'll go back to the config file
6:52:42
again i'll make this private okay and here i will comment out this particular line
6:52:48
and here i can register it just like auth dot authentication provider and you will
6:52:54
just pass in the authentication provider object so now i can copy this pass it
6:52:59
just right here end it there you go done you don't have to do anything else
6:53:05
so this particular configure method now it is going to build the authentication
6:53:10
manager you can see authentication manager builder i think refti was asking me initially
6:53:15
obvious what do you mean by this authentication manager builder now we can understand is building the authentication manager
6:53:22
we do not create authentication manager object directly this guy is basically creating the
6:53:28
manager of that internal so i'll just tell you later but right now with this auth only we are
6:53:34
doing authentication provider and we are giving the provider name if we have multiple provider
6:53:40
then you can do again dot and you can put another authentication provider let's say otp authentication provider
6:53:46
okay otp auth provider who what we don't have right now so we can simply delete it and test our
6:53:54
one and only authentication provider that we have and let's see whether that is working or not okay
6:54:00
now let me do a control s and let me hit the username and password all right so right now let me take
6:54:07
control and let me give you a debugging deep dive and also let me tell you that how our authentication provider
6:54:13
is gonna work okay actually there was a lot of reputation that we have done with the previous
6:54:19
uh session that i have taken so i think that you know i can wrap everything off quickly and you guys will not waste time
6:54:26
and that's why i'm just re-recording this particular section of the course where i'll be running my custom
6:54:32
authentication provider that i have created so i can simply do a ctrl shift r and i can go to my
6:54:38
custom form authentication provider and right here we have actually done some codes in this
6:54:44
and i'm sure that you would have pretty much familiar with this because i have done the same code changes
6:54:49
maybe in the second session of this particular episode okay so let me come from the very
6:54:56
scratch and you can see that i have a authenticate method because my custom authentication provider implements
6:55:02
the authentication provider and it has the authenticate method and it has the supports method and we
6:55:08
have already seen this particular method in the last session we have a you know authentication type the type of the
6:55:14
authentication is username password authentication token as you can just see right here and i'm
6:55:19
comparing with this authentication type whether this authentication type which is coming by the manager
6:55:24
basically supports my current authentication type which is username password authentication token
6:55:30
and obviously if it supports it is going to execute the authenticate method and let me quickly give you a deep dive
6:55:36
that whatever we have done so far in whatever the core changes that i have done all right so first of all i'll get this
6:55:42
authentication object by my manager and this particular authentication object will have the details of my
6:55:48
username and my credential okay which is my password so i'm basically retrieving my
6:55:53
username and password in the line number 34 and 35 and right here in the line number 39 if you see
6:56:00
this particular line here i'm making a dow call and this time i have done a little bit of code changes to my dow method
6:56:07
and basically right now this find customer by customer name where we'll be providing a username
6:56:13
the username that we are basically getting from our authentication object we are basically doing a query to our
6:56:20
database to find the customer name or find the user name if it does exist now database so right
6:56:27
now if i'll be going into this find customer by customer name if i'll be opening the implementation of this here i have done a little bit of
6:56:34
code changes so you can see uh this particular method called find customer by customer name
6:56:40
is taking a name right here and it is gonna do a query so previously
6:56:46
we were using query for object and i have modified this query for object to query
6:56:51
and right now you know that query method will return a list of customer even though the i mean we are doing a
6:56:58
single query just right here select star from customer where username is equal to something
6:57:03
then obviously we know that in our customer database there will be only one user will be present with the same
6:57:10
username so at any point of time there will be only one user will be present with the same
6:57:17
username so that's what i'm doing just right here i am basically making a query and finding all my users
6:57:24
which is available in our database with a particular username and obviously you know that this particular statement will always
6:57:30
return one record so that's what i'm doing i'm doing a jdbc template.query passing in the sql
6:57:36
and whatever the name is coming over here i'm putting it in an argument passing it just right here using a bin property raw mapper to map
6:57:43
uh you know the retrieved record from the database to my customer instance which is this one okay
6:57:50
so all this data will be retrieved and will be mapped to this customer object
6:57:56
by the help of this bin property raw mapper and obviously you know that query method will return me a list of customer
6:58:02
back and obviously as i have told you inside this customer subject there will be only one record present in
6:58:08
any point of time as this one will return me one record uh you know always and i'm returning this list
6:58:16
object back directly to the method whoever is going to be calling this particular method and we will be returning this list of
6:58:22
customer object right now i'll be going back to my uh my form authentication provider if i'll be
6:58:29
going over here right now as i have told you in the line number 39 just right here i'm just making a db
6:58:36
call this is gonna get me a list of customers back and obviously only one record will be present inside this
6:58:42
and that's where i'm just trying to write a if clause so you can see i have a if clause and i have a else
6:58:49
clause just right here what i'm doing inside the if clause basically the if clause will be only be executed
6:58:56
if this if clause will only be executed when these customers will have a data inside it if this
6:59:04
customer list should contain at least one object inside it okay
6:59:10
right now whenever we make this particular call with a username if the username is actually there in our
6:59:15
database so obviously that record will be retrieved and this particular list will have one record inside it okay
6:59:22
so i'm just checking here if the customer.size if this customer's list.size
6:59:28
is greater than zero if there is at least one object present inside this particular list then we will go into this particular if
6:59:34
clause else we will be throwing a bad credential exception saying that the user does not
6:59:40
exist in our database okay so right now what will happen inside this if clause right now let's dig into
6:59:46
that okay first of all if the data is there inside the customer subject
6:59:52
or inside the customer list i'm finding the first element or first object from this customer and
6:59:57
storing it just right here and of course i got back my customer from my database okay and once i get my
7:00:04
customer back here from the database i'm just trying to match the customer
7:00:09
password i'm just using an encoder.matches and i have told you this encoder is basically my
7:00:14
password encoder and i'm doing a password encoder dot matches just right here in the line
7:00:19
number 47 okay so i'm just doing it encoder.matches i'm just matching the password and this
7:00:26
password is basically the one that i pulled from my authentication object and this authentication object i
7:00:32
got from my filter so whatever the authentication of authentication object that we have created from our username
7:00:38
password authentication filter by you know putting the username and password entered by
7:00:44
the user that particular password i have retrieved it just right here and that
7:00:49
password right now i'm comparing with the password that i have stored inside my database
7:00:54
because this customer object that we got from the database only by doing a query or by by doing
7:01:01
uh a code it does right here okay from this customers we got the customer object back right now we are just comparing this
7:01:07
customer password which is stored in our database is messing with our current password or not
7:01:12
so once the password matches if the password matches i'm running another if inside it and i'm basically
7:01:18
granting the access or granting the roles that i have in the database for that particular customer i'm
7:01:24
granting the roles just right here creating the authorities object and adding the role the
7:01:30
the role that we have inside the database stored that role only we are i mean giving to this authorities or we
7:01:36
are adding to the authorities and now we are creating a username password authentication token
7:01:42
which is my authentication object i'm creating a valid authentication token here by passing in the username by passing in
7:01:49
the password and passing in the authorities and this authentication token we are creating
7:01:55
when both the username and password matches right and if the username and password
7:02:01
does not matches then this else will be executed which will throw the bad credential exception
7:02:06
and it will say invalid username or password right i hope this is making sense and i can
7:02:12
remove this return null just right now it's not needed and do a control a control shift f to
7:02:17
format your code and this is the code that we have written for our authenticate method can i make it more
7:02:25
smaller okay right now i just want to put it in one screen so that you guys can see well
7:02:31
that's the code that we have written all right so right now i i believe that
7:02:37
authenticate method is making sense and of course we have right now register this authentication
7:02:42
provider with our authentication manager builder and if i'll be going to the configure method or
7:02:48
config method if i'll be going to config file first of all
7:02:54
that's going to be my securityconfig.java there are a lot of things just right here do not worry because you will be
7:03:00
learning everything in the course as i said i'm opening this particular project after the course is complete
7:03:05
but you can see that here i have added my authentication provider to my configure method so this is my
7:03:11
configure method which takes the authentication manager builder and of course i have told you that this authentication manager builder
7:03:17
is gonna help you to build your authentication manager object if you're gonna click over here in the authentication manager builder
7:03:24
okay you can see that there's a class and this class is gonna be used to create or build authentication manager
7:03:32
object that's why the name of this class is authentication manager builder you can see here used to
7:03:38
create authentication manager object and you can read the documentation allows for easily building
7:03:44
in-memory authentication ldap authentication jdbc authentication adding the user detail
7:03:51
service and adding the authentication provider to this authentication manager builder so this authentication manager builder
7:03:58
is going to help us to create the authentication manager object so right now this configure method
7:04:03
inside our spring security filter chain inside our spring my my spring security
7:04:08
config is going to help me right now to attach a authentication provider with this auth
7:04:14
object and that's what i'm doing just right here i'm doing auth dot authentication provider
7:04:20
and adding my custom authentication provider that i have created a bin for just right here
7:04:25
okay and previously in the course we have added also the user digital service with our authentication uh manager
7:04:32
builder so with our authentication manager builder which is our authentication manager we can either attach a user detail
7:04:40
service or authentication provider based on our need and right now we are going with the
7:04:45
authentication provider and our user detail service impl if you if you remember we already has a
7:04:52
user detail service impl this is also a user detail service method we have created
7:04:58
earlier in the course right now there is no value to this this is useless right now this code will not
7:05:04
execute at all because this load user by username this thing we are not at all
7:05:10
using right now we are just removing the dao authentication provider completely and that authentication provider
7:05:16
basically used to use our load user by username method and right now we do not have any dow
7:05:21
authentication provider because right now we have created our own custom authentication provider just right here
7:05:27
and i am giving all the responsibility of loading the user and checking the password whether it is
7:05:33
valid or not all these things that i'm doing just just right here and one particular provider only taking
7:05:39
care of the validation stuff so i'll be going to my spring security config.java and this is the line that i
7:05:45
have added and i think i'm all set to run this particular application first of all before i do anything
7:05:51
if i'll be going to my login application okay and i'm gonna do what i'm gonna give a
7:05:57
valid username and password and if i'll be going to my custom login page again
7:06:02
uh either my server is started or not i think my server
7:06:07
[Music] my server is started or not i think it stopped let me start my server
7:06:13
and now i'll just do a test for one time and then i'll just do a debug for one more time and then i'll be
7:06:19
wrapping up this particular session okay my session my my server has been started
7:06:24
i have given a username called avi and the password i'm gonna give av one two three four five six do i enter
7:06:32
and you can see i have come to process login why is that can i remove this do i enter it again can i do
7:06:38
a login again a b and a b one two three four five six do i enter and there you go i'm
7:06:45
logged in and right now basically uh you know i have used
7:06:51
my authentication provider here and right now i can i can basically do what i can go to my home page and there you
7:06:58
go it's saying hi ob right so this authentication which has happened all the responsibility
7:07:04
uh has been taken by my custom authentication provider and not by the you know user detail
7:07:10
service which is my user data service can i go and do a star user detail service impl this user data
7:07:17
service that we used to use earlier right now we are not using it okay so to make sure that
7:07:23
i can put a break point in the line number 27 and you will be seeing this user detailed service will not be
7:07:28
executed and if i'll be going to my authentication provider i can put a breakpoint in the you know supports method just
7:07:36
right here in the line number 77 and also i can put a breakpoint here in the line number 34 method
7:07:41
i'm in the authenticate method right now i can stop my server and can start my server in debug mode
7:07:48
so i can start my server or application in debug mode
7:07:54
and right now once this start tell me if you are enjoying this particular course or you are already fed up with me
7:08:02
so right now i'm just doing debugging okay so right now let's go there to the insert title here do a log out
7:08:09
okay i'll i have just done the out now i'll be just start debugging by hitting the username and
7:08:14
password first of all i'll go to the debug log and i'll be uh checking all my debug points are set or not
7:08:20
so one debug point is there in the customer user data service imtl and couple of debug points that i have
7:08:26
set in my custom form authentication provider one inside the authenticate method one
7:08:31
one inside the support method that is fine let me go to the login page and let me give my username and password
7:08:38
so my username is avi and my password is a v123456 do i enter and obviously it is asking me to
7:08:45
switch and now you can see the flow straight away come to my custom firm authentication provider that java
7:08:52
is asking me to switch but i won't be switching so right now is inside the support method and obviously the current authentication
7:08:59
that we are getting is the username password authentication token so right now we are comparing either the authentication that we are
7:09:06
getting here is it same or equals to the username password authentication token and of course yes so the supports method
7:09:13
will be execute and it will go into the you know authenticate method and i don't want to switch so i'll do a
7:09:20
no so right now i can understand that you know my authentication provider is
7:09:25
only getting executed and the flow did not went to customer user detail service impl so load user by
7:09:31
username method is right now not getting executed right so all the responsibility has been taken care by my custom authentication
7:09:38
provider right now of course in the authentication object we'll get the authentication token which is going to be username
7:09:44
password authentication token of course timeout happened i have to do something for this timeout
7:09:50
i'll do okay so anyhow the authentication happened and you can see the authentication token
7:09:56
is just there and if i'll do a step over it is gonna get my username and password whatever i
7:10:01
have given username is obvi and password you can see is a v123456
7:10:06
and now it is gonna do a db call and get the i'm from the database it's gonna get my
7:10:12
username do a step over i'll be getting a list of customer back
7:10:17
and that is going to be having only one customer inside that particular entire list
7:10:23
and of course is doing a dv call and this taking some time and right now i can hover over here and you can see i'm getting a arraylist
7:10:31
and inside that list only one element is there the size is only one
7:10:36
if i'll be expand this inside the entire list you can see only one a customer is there
7:10:42
all right if i'll be you know expand this you can see this is my details india over there gmail.com is enabled id
7:10:50
is one name is a village monica password is whatever loaded from the database role is admin and username is
7:10:56
avi so things are looking good so of course this list size is gonna be greater than zero because we have one element present
7:11:03
here if i'll do a step over we'll get the customer from the list now once we get the customer from the list
7:11:09
we'll get back a customer object now we will do a password encoder that matches and of course if we have given
7:11:15
the valid password this is matches will be true and if the use matches will be true the if clause will
7:11:20
be executed and right now if i do step over you can see i'm granting the authorities
7:11:25
and once i'm granting the authorities or i'm i'm i'm basically adding the authorities to
7:11:31
this authorities list i'm creating a valid token just right here and once i have a valid token just right
7:11:36
here the flow will be go back whichever the method call this particular method so which method
7:11:42
call this authenticate method you know that right authentication manager call this particular method if i'll do a step
7:11:47
over it will be going back to my authentication uh map oh sorry provider manager so right
7:11:54
now if i'm gonna go back to here you can see this particular line executed and here we are inside the
7:11:59
authenticate method and this is inside your provider manager so i think you got the thing so provider manager
7:12:05
will right now get the result back and this is basically your authentication token and this
7:12:11
authentication token will be returned to this uh i mean it will be returned by this authenticate method to the
7:12:16
authentication filter so right now here you can see if you go to end you can see right now we're returning
7:12:22
the result that we are retrieving just right here okay this result
7:12:27
whatever we have retrieved that that particular object talk valid authentication token
7:12:32
is right now will be retrieved to your you know uh if i'll do step over step over step over it will keep keep helping keep doing it
7:12:39
it will be go back to our authentication filter now if i'll do a resume so the authentication happened perfectly
7:12:45
so now this thing we have seen now one more okay the timeout happened that's why i'm
7:12:50
still in here i can do a skip breakpoint if i'll do a login so i can do a login again
7:12:58
so sorry okay do i refresh okay so right now i can just do a login
7:13:04
again so copy and op123456 to
7:13:11
enter and of course i am logged in and you know that my authentication provider is working
7:13:16
pretty well okay so i can just simply do a log out right now
7:13:22
all right so right now what about an invalid scenario if i'll be going over here
7:13:27
and if i will be giving an invalid username let's say ob and an invalid password let's say the
7:13:33
valid username but a invalid password i'll just give a random password here so if i'll give you a random password
7:13:39
here and if i'm gonna activate my breakpoint if i do a login first of all i i won't be doing a switch you can see
7:13:46
the supports method of my uh my custom home authentication provider method called i'll go to the
7:13:52
next breakpoint i won't be switching so right now you can see i'm getting my username password
7:13:57
right now i'll be obviously will be doing a db call to get my customer and
7:14:03
of course the username that i have given that i got over here is avi i've given a valid username
7:14:08
but the password i have not given a valid password is a random password just right here so now now of course you know there is
7:14:15
one valid customer inside that so it will go into the if clause it will get the customer but when
7:14:22
it is gonna compare my password this is matches is gonna be false and if it is gonna be false if i'll do a
7:14:28
step over it is going to throw us a bed credential exception invalid username and password if i'll do
7:14:34
a resume so there you go so basically you can see that you know in the login page i'm just
7:14:40
getting invalid login or password
7:14:57
all right so right now let's do a final time debugging okay so what we'll be doing here let's
7:15:03
come from the first okay so this is our custom authentication provider
7:15:08
but first where our flow is coming to our filter right to our uh you know username password
7:15:14
authentication filter can i open this up so in our username password authentication filter we know
7:15:20
that we have a attempt authentication method and here we are basically making a call to the manager
7:15:26
in the line number 89 okay so let me put a breakpoint in the line number 89 and also let me put a breakpoint in the
7:15:32
beginning of this particular method which is 76 and right now this get authentication manager we are getting the
7:15:38
authentication manager object here and we are sending our authentication request which
7:15:44
is our username password authentication token to our authentication manager authenticate method we are passing this
7:15:50
auth request to here i have told you very clearly in the last session right so basically we are
7:15:57
calling the manager authenticate method from the filter okay so this is
7:16:03
our username password authentication filter so let's go to the authenticate method of our manager if i'll be opening the implementation
7:16:10
i'll be getting the provider manager let's go to the provider manager and i am inside the authenticate method
7:16:15
or power provider manager and right now i'll be giving another breakpoint here in the line number 181
7:16:22
because i know that flow will be coming to here because this method is getting called by the filter and right here it will also come to this
7:16:29
for loop i'll be putting another breakpoint here in the line number 188 okay and right now this authenticate
7:16:35
method will call my provider which is my my custom form authentication provider
7:16:42
to this provider authenticate method that we have create here okay so this authenticated method will
7:16:48
be called when if i'll be going to my provider manager if i'll be going into this for loop so
7:16:54
here i can see that in the try try block i'm basically making a call
7:17:00
i'm doing provider dot authenticate right so i'll be giving you another break point here in the line number 199
7:17:06
and if i'll be doing a open implementation to this authenticate method of my provider if i'll be doing your open
7:17:12
implementation there are so many provider but this is the provider method that i have created which is called my custom
7:17:18
form authentication provider if i'll be going over here i have already given a breakpoint here in the line number 34.
7:17:24
right now i have already started my application in debug mode let me give you a valid username and password let's
7:17:29
say ob and one two three four five six do i enter i'll do a i won't be doing a switch
7:17:37
let's do a switch okay so right now let me expand this first of all i'm
7:17:43
inside just see here where i am i'm inside the attempt authentication method
7:17:49
of my username password authentication filter right you can see that i'm inside my username password
7:17:55
authentication filter okay so now here i'm getting my request on response from the request
7:18:02
i'll be i'll be i'll be getting my username password so all my username which is gonna be ob and
7:18:08
password which is gonna be a v123456 will be captured here then i will be
7:18:14
doing what i'll be creating a username password authentication token in the line number 89 if i'll be doing a step over so with my
7:18:21
username and password which is ovnrv123456 with these two
7:18:26
things i've created an authentication token and right now in the line number 96
7:18:32
this particular okay it's again get timed out not a problem so here i'm basically making a call
7:18:38
directly to the authentication manager authenticate method because that's gonna be helping me to authenticate the
7:18:44
request and gonna be uh getting me a valid authentication token okay so right now let me do a resume if
7:18:51
i'll be doing a resume or step into it will be going into this method which is going to be authenticate
7:18:56
method of authentication manager so right now if i'll be doing a resume
7:19:02
i have already given a breakpoint in the authenticate method okay in this authenticate method inside
7:19:07
the provider manager so i am inside the authenticate method so if you guys remember i have already
7:19:13
explained in the line number 181 so here i will get the two test
7:19:18
uh variable and this variable will be initialized with the authentication type so this is going to be saying
7:19:24
authentication dot get class whatever the authentication object that we have sent from this username password
7:19:30
authentication token so here this authentication request we have passed this is a type of username password
7:19:36
authentication token that type only we will be pitching from the provider manager right now the
7:19:43
provider manager need to know that what is the type of the authentication the user is want to do
7:19:48
based on that type it is gonna call the a write provider or the right
7:19:54
authentication provider right so authentication manager need to know what is the type of authentication that
7:20:00
we are trying to do if i'll do a step over if i'll be hover over this to tests you can see uh the two test
7:20:07
variables right now having a authentication token username password authentication token which is the type of authentication that
7:20:13
we are trying to do right now okay so right now if i'll do a step over step over step over step over step over
7:20:20
because i really don't care about all these variables because i i am i'm only showing you this to test
7:20:26
what is we are trying to test right now this is going to be our username password authentication token
7:20:31
now the question is which is the right provider which can execute this particular
7:20:37
or validate this particular authentication object right now we will be running a for loop and that will be getting the data from
7:20:43
the get providers so what will be this get providers if i'll be clicking over here this get providers basically if i'll be hovering
7:20:50
over here it can it will be giving me a list of authentication provider so if i'll be clicking on this method
7:20:56
you can see it is basically giving me a list of authentication provider so if i'll be hovering over this return
7:21:01
you can say right now it is having a different provider okay this is not our provider right
7:21:07
it is something called anonymous authentication provider i will tell you that when we will get this provider
7:21:12
inside this element data it got anonymous authentication provider as a provider right now this is not our
7:21:18
provider this is one of the default provider that we have we will be coming back to this but right now the question is if i'll be
7:21:24
doing a step over you can see right now from this get provider the current provider will be
7:21:29
getting his anonymous authentication provider this is one of the spring default provider but the thing is that
7:21:35
the anonymous uh the question is the anonymous authentication provider that we are getting this right here
7:21:41
is it going to handle it is is it going to validate this username password authentication
7:21:47
token is it going to support it so right now this there is a support method it's going to run the support
7:21:52
method provider object is what anonymous authentication provider it is gonna run the support method of
7:21:59
anonymous authentication provider by passing in the to test to test variable is username password
7:22:04
authentication token right now this provider whatever the provider it is this guy will say no i cannot
7:22:12
basically support this kind of authentication which is going to be username password authentication token
7:22:17
so you can see that it will be executing this much it is going to return you false and we are making the false to
7:22:24
true okay if it is if we are making the false to true by giving a you know not mark here it
7:22:30
will be going into the e block because right now if the complete statement become true
7:22:36
and right now it is saying continue continue means all this logic that we have written this
7:22:41
logic till till the last we know where where we are returning something till here till here this particular logic will not
7:22:48
be executed and the loop will be continued this particular things will be ignored and here we are saying that well this
7:22:55
provider does not support to test to test is going to be username password authentication token
7:23:01
as it is not supporting this authentication type let's look for the next provider now if i'll be doing a resume or if i'll
7:23:08
do a step over you can see we came out of this loop all this logic did not happen or did not execute it right now if i'll
7:23:15
be hovering over the provider are we going to get all our providers back can i go to the get providers
7:23:20
method if i'm gonna hover on this providers now we got one data and now still it is anonymous authentication
7:23:27
provider i don't know why it is happening is it because uh our con our connection is timed out
7:23:33
right now let's try this right now if i'll be again doing a step over so let me do it another
7:23:41
okay hold on hold on i'll do one thing inside this uh try block okay i'll be putting
7:23:49
where is the try block okay inside this try block where basically i'm calling the authenticate method of the authentication provider
7:23:55
i'll be putting a breakpoint here right here well i'm not able to put it okay let me
7:24:01
do a step over step over okay right now again it is coming to this particular method or not a problem
7:24:06
so right now if i'll do another step over what is the two tests to test is username password authentication token
7:24:12
that's fine if i'll be doing a step over step over step over step over step over step over again
7:24:18
what is the provider that we are getting there we go we are getting our my custom form
7:24:24
authentication provider hold on right now i will see an interesting thing right now this get providers method it will be hovering over here
7:24:30
it will be having your provider i think the first two requests the first request i understand
7:24:35
why what is this anonymous authentication provider i'll be telling you in a minute but you understand this much my custom
7:24:42
form authentication provider okay right now this is your own provider that you have created just right here
7:24:49
it will be opening your you know complete data right now how many providers that we have added to
7:24:54
your authentication manager there is only one provider that we have added and that is called
7:25:00
my form authentication provider right so right now inside the for loop if i'll be going to
7:25:05
my authenticate method inside this authenticate method the two tests we already got the authentication type the type of the
7:25:12
authentication that we are trying to do is username password authentication token so this is something that we want to
7:25:17
test right now we are inside the for loop and we have the get provider method and
7:25:22
it got us the first provider and the first provider is my custom authentication provider
7:25:28
now we are going to run provider.support method i am sure that if we have a breakpoint
7:25:35
right now here in the line number 77 of the supports method of my authentication my form authentication
7:25:42
provider if i'll be going to my provider manager right now this one will make a call to
7:25:48
my support method and that support method will say well i'll be able to handle
7:25:53
this kind of authentication type because right there in our custom provider we have
7:26:00
said that here we'll be able to support the username password authentication type so
7:26:05
this particular method will be returning us true okay so right now if i'll be going to by
7:26:11
going to be my going to my provider manager if i'm gonna be do a resume i know that it is gonna go
7:26:17
to my support method see the support method is getting called right now the flow came to the flow actually call
7:26:23
my support method of my form my form authentication provider and now this guy will return you true if
7:26:31
i'll do a step over now it again came back to here this would have written us true and we are giving a not to this
7:26:38
and this is gonna be false if it is gonna be false it will go out of this particular if clause and it
7:26:44
won't be going into the if clause so the continue will not be executed if the continue will not be executed
7:26:51
then rest of the code that we have here is going to be executed so this if block we really don't care about this they are
7:26:57
doing some debug stop if the debug is true then they will be logging something to our console and
7:27:03
obviously right now debug what is the work i think they work should be false because right now logger dot is a debug
7:27:10
enabled we have not set the debug to true so right now this debug will not work so
7:27:15
it will be go out of this if clause i really don't care about this particular statement but think about this see line number 199
7:27:23
this is the hero of our movie right now so right now we are doing a provider dot authenticate now we are doing a
7:27:31
provider dot authenticate right now we are calling our provider our provider is my cost
7:27:37
my firm authentication provider we are calling the authenticate method of our my custom form authentication provider
7:27:45
to for our my custom authentication provider authenticate method will be got called right now
7:27:51
we are basically passing our authentication object this is the object that we got right here in our authenticate method of
7:27:57
our provider manager and this authentication object has been given by our filter
7:28:02
okay so right now that object we are passing to our provider and right now our provider is going to be
7:28:08
validating this authentication object right now right over our our method
7:28:13
our authenticate method of our authentication provider if we have a breakpoint here in the line
7:28:19
number 34 right now if i'll be going into our provider manager and if i'll do a resume i am sure that
7:28:25
it will go to my next breakpoint and obviously i do have a breakpoint in the authenticate method or inside my
7:28:30
custom authentication provider which is my custom authentication provider so right now if i will be just
7:28:36
giving a resume okay you can see right now the flow came to here to my authenticate method of my
7:28:44
custom authentication provider if i'll do step over step over step over all this all these things will be
7:28:51
executed um right now it is going to do a db query will find the username right now everything will happen you
7:28:58
know it will go into the if clause it will password will match it will grant him the authority and it
7:29:03
will create a new username password authentication token and this username password authentication token which is my
7:29:10
authentication object will be right now returned to my provider manager or to my authentication
7:29:15
manager blog came back to the provider manager right now we got the result back
7:29:20
right this result is gonna be a username password authentication token right now what will happen this token
7:29:28
will be given back to my filter so right now you can see all the data are there principal is obvi
7:29:34
credential is ob123456 and right now all the datas are there so
7:29:40
this particular object right now we are going to return if i will be going back to the down
7:29:45
you can see will be returning this result but there is a very nice thing we are doing just right here inside this if
7:29:51
clause i'm coming back to this but here we'll be returning that result whatever the result we got it
7:29:56
from here right in the line number 199 whatever the rest of the things they are doing here forget about this for now they will be
7:30:03
doing a lot of different checks thus we we really don't need to care about right now here we get the result
7:30:09
from our uh provider from our authentication provider authenticate method is validate the thing
7:30:15
it has pulled the thing pull the authentication data from the database and created a valid authentication object which is the username password
7:30:21
authentication token and given us back this particular object right now if i'll do a step over
7:30:27
step over step over now it will do some other thing i'll show you the interesting thing
7:30:32
right now see here now this if plus you just put a little bit of uh you know
7:30:38
um attention maybe you you're gonna have this question later in your in a course so see right now we
7:30:45
got the result back right so we got some result detail you can see this result is having all our details
7:30:52
people hover over here so we have our principal we have our principal is ob and the credential is
7:30:58
ob123456 now the spring security framework people says okay right now you got a valid
7:31:03
authentication object so that means the authentication happened perfectly if authentication happened perfectly
7:31:09
there is no need to store the credential in your authentication object so for security reason what they are
7:31:15
doing inside this if clause if i'll be going into this if clause obviously the result is not equal to
7:31:22
null so there is some results so it will go into the if clause and now they will be erasing my
7:31:27
credential after the authentication right now they will be basically erase
7:31:32
the credential from the result so now you will be saying no need to understand no need to
7:31:38
think okay how they are initializing what are the things happening here i'm just telling you maybe you can do that
7:31:43
debug stuff later but if i'll be just going forward you can see right now that erasing stuff
7:31:49
happened here so now it will be hovering over in your result so you'll be seeing that the credential is right now null
7:31:55
so that's why you'll be trying to do anytime authentication dot get credential in
7:32:01
your any of your controller the credential will be always null because we have wiped out the credential
7:32:06
right now in your in a provider manager layer so right here in your provider manager
7:32:11
authenticate method right now either out your credentials and that's why
7:32:16
the result the final result that we'll be getting here you'll be getting a username password authentication token which is a valid authentication object
7:32:23
but there won't be any password or credential attached to this because we have wiped it
7:32:28
wiped it out right right now if i'll be doing a step over uh okay we'll do one thing there will be
7:32:35
some so some other thing will happen if i'll do a resume the flow will be released basically the flow went back to
7:32:42
the where is my filter uh username password authentication filter
7:32:47
this particular line the flow came back to here and this line basically will get a valid authentication object back because right
7:32:54
now the authentication manager authenticate method which is going to be our provider manager authenticate method
7:32:59
is going to be giving us back a valid authentication object pack it is going to get us back
7:33:04
authentication object back and that authentication the attempt authentication method will be returning
7:33:10
and this object will be a valid authentication token right now which is our username password authentication token so this is how
7:33:17
the complete debug stuff happened right now you feel free to do the same thing by yourself try to
7:33:24
debug it for couple of time and these things will be so much clearer so right now
7:33:29
if i will be doing one more thing okay right now i have just shown you one uh
7:33:34
sony way thing right so if i'll be going to any of my controller right now just want to you know re-verify one thing if i'll be
7:33:41
going to any of my controller so how many controllers that i have can i go to some controller let's say i
7:33:48
have a login controller so okay i have a login controller i have a
7:33:53
my rest controller okay if i'll go to my rest controller okay so i have a simple rest method here
7:34:01
i want to show you something so if i will just write here something called
7:34:06
uh authentication object if you know that right i'll be just writing authentication authentication object
7:34:11
so right now spring will by default inject my authentication object just right here so obviously whenever i'll have
7:34:17
authentication username password authentication token will be injected to this which is gonna be my authentication
7:34:22
token right now if i'll be doing css out and if i'll be just doing user name okay
7:34:30
my username is going to be authentication dot get user or get
7:34:36
name or i can do get principle can i do a i can let me do get principal dot to
7:34:42
string it's gonna print my username and also let me print my password here let me say password and let me give a colon here
7:34:50
and let me print the password how can i get the password i can get it from the authentication dot get credential and i have told you
7:34:58
that i mean when the authentication will happen obviously by the time the flow will reach to my
7:35:03
controller to my handler method my my authentication would have already happened
7:35:09
if the authentication would have already happened the flow would have gone through the provider manager and if the flow would have gone through
7:35:15
the provider manager authenticate method now right here in the line number
7:35:21
here in the 232 here we are basically erasing our credential from our result
7:35:27
so the result that will be returning with that result the credential will not be available i've just now shown you
7:35:32
right so if i'll be doing a control s right now you'll be seeing that the password will be returned to us as
7:35:39
no all right so right now i'm just logged into my system but i won't be executing the url at least
7:35:45
before i go and before i wrap up this particular session i want you to try and test it by yourself at least
7:35:53
i'm just giving you a simple requirement so you have to just hit this url whatever the url that you have
7:36:00
and inside any of your handler method you take the authentication object just like this and just try to execute that and see
7:36:07
that this system.out.println that you have written here you should be getting the username
7:36:13
and the password the password according to me we should not get the password here
7:36:18
by the time the flow will reach to this particular handler method it should come by your filter so your
7:36:24
filter has already executed a manager and the manager is basically wiped out the credential from this
7:36:30
authentication object so inside here you should not get any authentication credential so you'll get the username
7:36:37
you'll get the rules but you won't be getting the credential because that's been wiped out for security reason so please go ahead
7:36:44
and do try and test these things whether it is working or not that's a simple assignment this is a village
7:36:50
signing up
7:36:55
[Music]
7:37:11
[Applause] [Music]
FAQ 1 - .What happens after a successful authentication?
7:37:42
all right so one question that i always get from my students that a village you know whenever you
7:37:48
basically put your username and password and when you dodge a login basically whatever i understood that
7:37:54
this flow will go to username password authentication filter and it will go to the attempt
7:38:00
authentication method right so right here inside the attempt authentication method it will do um create a authentication
7:38:08
token of username password authentication token which is the implementation of your authentication
7:38:14
and this token it will pass through the authentication manager and authentication manager authenticate
7:38:19
method will pass that particular request again to the provider which is gonna validate this authentication request
7:38:25
and it's gonna give us back a valid authentication token so we'll get authentication object back
7:38:31
and that object will be returned by this attempt authentication object and what happens after that
7:38:38
okay i understand this is your filter this is your username password authentication filter now this filter attempt authentication
7:38:44
method will returns you an authentication object back perfect now whatever you have given in the slide
7:38:50
for an example for an example if i'll be going to the slide not this one if i'll be going to which
7:39:00
one spring security evening okay if i'll be going to the one of the slide
7:39:06
whatever the discussion that we had have earlier that once this authentication filter
7:39:12
converts this object to authentication it will go through the manager and manager will give it to the provider
7:39:17
provider will give the object back after validating it then this validated authentication object
7:39:23
will come back to the authentication filter so till now you have told me till this and what happens after that and i told
7:39:30
you right this object if this object has successfully validated and we got a authentication
7:39:35
object back by the manager then this object the filter will store inside the security context holder
7:39:41
so that next time when someone is trying to login again this process will not happen again and
7:39:48
this authentication object which has been already validated that object will be retrieved from the
7:39:53
security context holder now they asked me like okay can you show me that
7:39:58
when it is happening okay it's very very easy if you are someone who wants to learn about it if i'll be going back to my
7:40:06
eclipse so right here you can see i'm inside my username password
7:40:11
authentication filter here i am inside my authentication method now i have told you that someone
7:40:17
calls this authentication attempt authentication method who is that someone who calls this particular
7:40:22
method so this method will be called by this abstract authentication processing
7:40:29
filter because i told you inside this class we do have a do filter
7:40:35
and this do filter only you know calls the attempt authentication method just right here inside the do filter it
7:40:42
calls the attempt authentication object by passing in the request and response that we have retrieved right here
7:40:48
from this request and response of the filter okay so now once the attempt authentication
7:40:53
method which is your you know method which has been overridden just right here inside your username password
7:40:59
authentication filter this attempt authentication will give your authentication object back so whenever inside the abstract
7:41:05
authentication processing filter which has a do filter method whenever it calls that attempt authentication method
7:41:12
just right here it will give us the auth result back right you can see this auth result is
7:41:17
the authentication object which has been declared here so right now we get the authentication
7:41:23
object right here inside the filter only now this authentication object once it get it
7:41:28
here now this authentication object it will forward it you can see do filter will do what you can see right
7:41:35
now uh right now right here we are getting the authentication object which is a valid authentication object
7:41:40
back right here in the line number two one two now it will be going down right and if
7:41:46
you'll come to down right all the way to down you can see it is going to call a method called
7:41:52
successful authentication so the do filter method okay the do filter method
7:41:58
makes a call to the attacker authentication get the auth result back this is your authentication object this
7:42:03
author result is your authentication object once it's get its back now with this authentic
7:42:09
with this auth result object it basically makes a successful authentication call so there
7:42:14
is a method called successful authentication where it is going to pass the request a response chain
7:42:20
and auth result this request response you know right what is the request and response the request and response is here http
7:42:27
servlet request servlet response right so request response and
7:42:33
uh the chain chain is your filter chain if you click here the chain is your filter chain i told you right let's say you are doing
7:42:40
something inside the filter once you are doing something inside the filter you do you do something with the
7:42:45
request you do something with the response or whatever you want to do then you pass the request in response to
7:42:51
the chain right you you basically do chain dot do filter and you pass the request and response so that that
7:42:58
request and response will go to the next filter which is there inside the chin for an example right now we are inside
7:43:05
for an example we are inside let's say um username password authentication filter
7:43:11
once this particular filter does this work we will pass the same and request and response object
7:43:16
to the next filter once this does the work we'll pass the next filter uh the request and response subject just
7:43:22
like that the request and response object will go to each filter and once all the filter executions are completed
7:43:29
it will go to our controller right so right now that thing is happening here with this do filter they are not doing
7:43:36
chain dot you know filter they are not passing the request and response object right there rather inside the do filter they are
7:43:42
getting the authentication token from the attempt authentication method and once
7:43:48
once they get the object back they are calling a successful authentication open successful authentication they are
7:43:53
calling this method and passing in request response chain and auth result this auth result
7:43:59
is the one that we got by making a call to the attempt authentication now if we'll be going to the
7:44:05
implementation of this you can see inside this method they are doing certain things
7:44:11
but one thing i will just drag your attention to and inside this method only look at this
7:44:17
okay it is doing security context holder dot get context okay from the security
7:44:25
context holder it is trying to get the context okay so right now i told you if i'll be going
7:44:32
back to that diagram where is that diagram right here this is our security context holder
7:44:37
inside the security context folder basically there is an extra layer okay so this the exact thing is just
7:44:43
like this security context holder inside this security context holder there is
7:44:49
something called context okay so inside this context basically we
7:44:56
store this object okay just like this okay so inside this security context
7:45:03
folder we have a context and inside that context object we store this authentication
7:45:09
object just right here so uh previously i told you just like this directly i put this object just right here
7:45:15
but in real time inside security context folder inside the context this object will be there and you can see right now inside the
7:45:22
successful authentication what is happening they are writing this line security context holder
7:45:27
from this class or from this uh this is a class from this class they are getting
7:45:33
the context and inside that context they are setting the authentication and they are putting the auth result see
7:45:39
this auth result we are getting right here right inside the successful authentication method we have the authentication object
7:45:46
this is coming from the filter right this object auth result object we are placing it inside here look at
7:45:53
this line only line number three one six security context folder dot get context sketch the context object and with that
7:46:00
context it set the authentication which is auth result now this object
7:46:05
sorry this object right now gets stored once it's go by all the layers once it's come
7:46:12
back the filter will put the object inside the context object and now this object will be there let's
7:46:18
say next time if the same user is doing a login right now this process will not happen
7:46:24
you can see before the if you will see your you know if you'll see your you know filter chain
7:46:34
so this is your username password authentication filter right which basically handles your form
7:46:39
request before that there is one more guy that is called security context persistence filter
7:46:46
and this guy will do what it will basically see if the new request is coming let's say
7:46:52
right now another request is coming first of all it will hit the authentication filter right there are so
7:46:58
many filters are here first it will go to this filter see before username password authentication
7:47:04
filter there is one more filter in the chain and this filter will do what it will see okay with this request
7:47:11
is hitting if this request is hitting with this request is there any cookie is there i
7:47:16
told you no whenever there is a successful login happen there is a cookie created there is a session created
7:47:22
and with that session only we trust the user right so right now whenever the the authentication happen
7:47:28
the session will be there the session object will be there inside the request right so for an example can i do the
7:47:35
same thing somewhere else right now let's copy this particular link and let me go to a web browser let me go
7:47:41
to safari and let me create a private window okay let me do control b
7:47:47
and if i'll do paste it what will happen first of all let me do one thing in safari can i go to developer mode
7:47:55
can i click over here develop and can i click on so web inspector okay can i
7:48:03
just take it to a take it to here bookmarks
7:48:10
so okay okay this is a private window right so it will it will be a problem so let me
7:48:15
create a normal window do a control b enter okay so i got this particular custom login page i'll be going to the
7:48:22
develop option here and i'll be going to so web inspector it will show me the things
7:48:28
and i'll be going to the storage and cookies okay so you can see there is one cookie created right now
7:48:33
but this is not been authenticated this cookie has not been authenticated yet but let's say if i'll be giving my
7:48:39
username let's say avi and obi one two three four five six and if i do enter and you can see right
7:48:46
now what is happening i am logged in and right now as i am logged in so there is one cookie got created there
7:48:54
is a session got created and this is the session id which has been already authenticated right now if i'll be going
7:49:01
to any other url let's say home you can see that right now i don't have to authenticate hack again
7:49:07
and how that thing is happening because whenever i am hitting this request class home whenever whenever i'm hitting
7:49:14
this request this request whenever it is hitting my server with that request this cookie is
7:49:19
also going right you can you understand this from my cookie session in my spring mbc intermediate series
7:49:25
i have told about you know how cookie and session works this particular session id will go with my request and gonna hit my server
7:49:33
and whenever it is gonna hit my server whenever okay there and whenever the request will
7:49:39
hit to the filter first of all with this request right now there will be a cookie coming right or there is a session coming and
7:49:47
there is an authentication filter and that authentication filter name is what it will be going to here to my to my
7:49:54
eclipse you can see there is a filter called security context persistence filter
7:50:00
this guy will do what from that request it is gonna find out that cookie and
7:50:05
from the cookie it will try to access that authentication object that object that we are storing inside
7:50:12
the context that object this authentication object it will be available inside the cookie also
7:50:18
it will be available inside the security context folder and this object also will be available inside the cookie
7:50:23
so whenever the session is coming with the request our persistence filter one of our filter
7:50:30
which is there in our filter chain which is called security persistence filter that filter will paste this
7:50:36
object from the cookie or station and we'll see that well this is a valid authentication cookie or
7:50:42
session available so i don't have to authenticate this particular request again so all these things will be skipped and
7:50:48
then only it will get this particular cookie again so right now you can think like right
7:50:54
here in the eclipse the security context persistence filter will help you to get the authentication
7:51:01
object from the cookie or from the session if available and it will create a valid
7:51:06
authentication token there itself and so that the username password authentication filter
7:51:11
doesn't have to do anything because the request has been already authenticated right here right here itself right and
7:51:18
that particular work has been done by this guy username password authentication filter
7:51:25
so right now i can i told you that inside the username password authentication filter we have attempt
7:51:30
authentication this method has been called by um you know the you know the do filter method and
7:51:38
inside the do filter method basically we are making a call to the attempt authentication
7:51:43
and it will get us the token back i mean the valid authentication object back and in the end we are creating a
7:51:49
successful authentication by passing in the request response chain and also we are passing a
7:51:55
auth result this auth result is the one that we got it from here while doing attempt
7:52:00
authentication we got it as a return okay and now that particular object will be going to the success of
7:52:05
success uh successful authentication method and inside the successful authentication method
7:52:10
open the successful authentication the username password authentication filter will do what it will basically store the store that
7:52:18
particular object this auth object or result object what is coming from our filter
7:52:24
after the successful authentication this object will be stored inside the authentication of get context
7:52:31
so inside the security context holder we have a context object inside that context inside the security
7:52:37
context folder thing like it's a container inside that container we have another container inside the
7:52:43
inside that container we have successfully store our auth result object inside that
7:52:48
container so container inside a container and inside that can think like a box inside a the main box
7:52:54
is a security contact folder inside that main box we have another box called context
7:53:00
inside that particular box we have our auth result which is our token which is our valid
7:53:06
authentication token very powerful object author of the result this is the object which is containing the details of the
7:53:13
successful authentications right let's say i have done a successful authentication my object is this one
7:53:19
my personal informations are there so it is a very heavy and secure object and that object will be
7:53:24
remain here okay inside the context and that's what this particular line
7:53:31
is basically doing this work okay security context folder inside that we have context
7:53:36
and inside that we have this particular object let me remove this context for now because next time whenever i'll be
7:53:42
telling you about these things again in detail i'll be again explaining this particular things for now let me delete it so i think you
7:53:50
got it right now what is the successful authentication this method is getting called from your
7:53:55
filter okay from here okay do the same debugging
7:54:03
maybe you can put at the breakpoint here and just try to see whether the flow is going into
7:54:09
the successful authentication whenever someone will do a login whenever he do whenever he does a login first the
7:54:15
request will come to here to this do filter method okay maybe you
7:54:20
can start putting a debug point here you can also put a debug point right here in the line number 212
7:54:26
and also you can go back to the successful authentication and you can put a debug point here in
7:54:31
line number 316 and you can see that at last this particular auth result
7:54:36
which has been created by my attempt authentication method this object will be stored inside the
7:54:42
context right here and then only this particular request response will be passed to the
7:54:47
next filter so you can see that the request response and this particular object has been passed to another
7:54:53
handler and that will do whatever is needs to do we really don't need to you know check about those things right
7:54:58
now if this is making you curious go ahead and start debugging again
FAQ 2 - What is AuthenicationManagerBuilder and usages inside configure method?
7:55:13
all right so one more question that i always get in my security config file i'm creating a security filter chain uh
7:55:21
by annotating this particular class as at enable web security and inside the
7:55:27
my security config class from this class actually which is web security configure adapter
7:55:34
i'm overriding this configure method okay and this configure method takes the authentication manager builder
7:55:40
as a argument so a lot of people ask that what is the use of this
7:55:46
authentication manager builder and how do you want to use it maybe i have discussed this couple of times in this
7:55:52
particular video but i want to repeat it one one more time this class authentication manager builder will help you to
7:55:59
build your authentication manager okay authentication manager builder so it's
7:56:04
going to be building your authentication manager object and to your auth object to this object
7:56:11
which is your authentication manager builder object you can just do auth dot in memory authentication you
7:56:19
are telling that to this authentication manager builder to this guy i want to use a in memory authentication
7:56:27
with the user blah blah blah password blah blah blah rolls blah blah blah and i want to use
7:56:33
this password encoder so you are saying that i am going to use a in memory authentication so if you're going to
7:56:39
control click on this i have already told you here in memory authentication
7:56:45
basically helping you to create a new in-memory details manager configure
7:56:50
and if you're gonna go into this particular class you can see this particular class has another
7:56:56
constructor which is creating your in-memory user details manager class okay and basically this is the class we
7:57:03
have already spoke about in memory use editors manager which basically stores your
7:57:08
you know objects inside the memory so to your authentication manager if i close everything to your
7:57:15
authentication manager to this guy you are telling that i'm going to use a in-memory authentication
7:57:21
or you can also do jdbc auth.jdvc dot data source and you
7:57:28
can pass in a data source object let's say okay so right now what you are doing
7:57:34
you are saying that i want to use a jdbc authentication with the data source given by this data source so right now
7:57:42
you are telling to this auth to this authentication manager builder to your authentication manager that
7:57:48
i will be using jdvc authentication to validate the incoming request authentication
7:57:54
stuff okay so if we're gonna again click on this is internally uh calls one of the
7:58:01
constructor calls another uh constructor here called jdbc user details manager configure
7:58:08
click over here at last you will be reaching here called jdbc
7:58:13
user details manager if you're going to click on here so at last this is going to be your jdvc user
7:58:19
details manager go to the top and you will be reaching here inside your jdbc user details manager whatever
7:58:26
we have spoken very detailed in our last video so jdbc user details manager
7:58:31
is getting internally used here perfect so i can close this class so right now i have told you that with
7:58:38
this auth you can either use jdbc authentication in-memory authentication
7:58:43
or you can do the ldap authentication as well i don't have the ldap jar yet included with my project but still
7:58:49
you can do the ldap authentication and also with this auth if you want to
7:58:55
take control uh you can also use your own user detail service to your authentication manager builder
7:59:01
to your authentication manager you can also tell that well i'm using my own user detail service i
7:59:07
won't be using jdbc user details manager or in-memory user device manager to make the authentication happen
7:59:13
i want to use my own user detail service by uncommenting this line i can show you that you can see
7:59:19
auth dot user detail service to this authentication manager builder i am adding the user detail service and
7:59:27
this is my user detail service impl if i click over here this is my custom
7:59:32
user digital service im field that i have created in this particular video and in this class we have our own load
7:59:38
user by username method okay i hope you understand this so to this
7:59:43
auth we can also able to add a user details or use a detailed service okay and also
7:59:51
last but not the least i have told you auth dot authentication provider also we can
7:59:56
do to this authentication manager to this particular auth object will be also able to add a authentication
8:00:02
provider if not the user details service we can also add authentication provider just like
8:00:10
our customer provider the one that we have just created this authentication provider also we can
8:00:15
directly add to our manager and can tell our manager that hey go ahead and use our custom
8:00:21
authentication provider just right here okay so this authentication manager builder will
8:00:27
help you to build your authentication manager object right so used to create a authentication
8:00:34
manager allows for easily building in memory of authentication ldap authentication jdbc
8:00:40
based authentication or by adding the authentication provider
8:00:45
or user digital services okay so i hope that it it is understandable
8:00:52
if you want to add authentication provider not only one you can add many providers you can just do dot and you
8:00:58
can just do authentication provider again and you can start adding multiple authentication provider or just similarly you can start adding
8:01:05
multiple user little service you can do everything with this auth object
8:01:10
okay hopefully it's making sense now let me do ctrl g and fix this stuff so that next time i
8:01:16
can show you this thing hope is making sense that what this authentication manager builder does
FAQ 3 -How the conversion between UserDetails and Authentication happens(Inside DAOAuthenticationProvider)?
8:01:32
all right the final faq okay even i have been personally asked this
8:01:37
question in the interview okay so they sometimes test your knowledge by asking this kind of
8:01:43
questions i'm inside my configure method of my spring security config dot java okay and i'm using in memory
8:01:50
authentication imagine this is the default you know spring security provides our
8:01:55
in-memory user details manager we are using that particular manager and we are trying to
8:02:01
uh you know set up a user with the username of v123 roll is something and there is a password
8:02:07
encoder all right so in this case we are using a in-memory authentication so of course someone whenever he tries to login by
8:02:14
default the in-memory user details manager class load user by username method will do the
8:02:20
trick for us okay for an example in memory authentication is internally gonna use in memory user details manager this
8:02:27
particular class and of course this particular class you know got a load you just by using a
8:02:32
method and i know you guys know about this okay so this particular method will do the trick for
8:02:37
me whenever someone logs in it is gonna uh you know call the user detail service and and
8:02:45
it's gonna use the password encoder to get me the user details okay give all your attention right the
8:02:51
question is let's say someone is trying to log in okay so the flow will go to where
8:02:57
control safety username password authentication filter well first of all the flow will go to here abstract authentication processing
8:03:04
filter we have a do filter okay and in the do filter uh is basically gonna call some here the
8:03:10
attempt authentication which is gonna go to username password authentication filter if i'm gonna open
8:03:15
the implementation it's gonna go to username password authentication filter now now you keep your attention see over
8:03:22
here we are calling the get authentication manager dot authenticate method so right now the
8:03:28
authenticate method will be called okay which is gonna be the provider manager this authenticate method belongs
8:03:33
to provider manager right right now there is no customized authentication provider available
8:03:39
so right now what is gonna be the default one which authentication provider will be called just right here provided authenticate method and
8:03:46
it's going to get us the authentication object so which which particular you know
8:03:51
method will be called which particular class method will be called if i'll open the implementation there are so
8:03:57
many things right but i do not have any custom authentication provider right now because right now i'm not
8:04:02
using or i'm not tagged anything with the spring security configure method so right here you can see that over here
8:04:08
we have you know we have tag authentication manager and we are trying to do some default kind of setup
8:04:14
so of course we have not tagged our custom authentication provider now the question is which authentication
8:04:20
provider will be used and of course you know about this if i'm going to go to provider manager this
8:04:26
authenticate method should be the dow authentication provider okay i think you remember that class name we
8:04:31
have discussed about that i mean previously in our session if i'll open the implementation of this provider and i'm inside the provider
8:04:38
manager this authenticate method will be called by the manager the one is going to be
8:04:45
called abstract detail authentication provider if i'll be going to over here abstract user details
8:04:51
authentication provider okay right over here we have a authenticate method of course we have authenticate method and i have
8:04:58
told you guys few days before we have a retrieve user method is there right
8:05:03
that retrieve user method will do what it is gonna get the authentication object from the
8:05:08
authentication manager and it's gonna retrieve the user and of course this retrieve user implementation
8:05:14
is there where inside the dow authentication provider so this is the this is the particular method that we
8:05:21
have seen initially right retrieve user method and retrieve user method is going to do this
8:05:26
this dot get user digital service dot load user by username and it will get the username from that authentication
8:05:32
object and then it will try to load the username okay so this is gonna call the load user by
8:05:38
using a method of whom let's say it is gonna call the load user by username method of in memory user
8:05:43
data service okay so in memory user details sorry in memory user tools manager
8:05:48
and this load user by using method will be get called and is going to get you back a user details subject and you know
8:05:54
very well about this right now they will ask you in the interview
8:05:59
right they will say okay so this dow authentication provider retrieve
8:06:05
user method is giving you what use your data subject right but
8:06:10
in your in your diagram if you're going to see your spring security diagram look at this so here the default flow is
8:06:17
so right now the dow authentication provider will use the user detail service and the password encoder and will get you a user detail subject
8:06:25
so by this layer the data authentication provider is returning you what look at that again the retrieve user
8:06:32
method is returning you the user details right but this object is what kind of object
8:06:38
this is the authentication object so how the dao authentication provider is converting the user details object
8:06:45
that it is retrieving by this retrieve user method here it is retrieving the user data subject
8:06:51
but finally we are transferring or we are we're sending a authentication object
8:06:56
back to the authentication manager so how that user details object that we got over here
8:07:01
how this object got transferred to authentication object and the answer for this is going to be
8:07:07
very very simple who has called this retrieve user method close this the retrieve user method is
8:07:13
called by the abstract user details authentication provider why is that because by default the
8:07:19
provider manager will call the authenticate method and the authenticate method implementation is available inside the
8:07:25
abstract user details authentication provider which is there inside the authentication.dao package right click
8:07:31
over here and it should have an authenticate method and inside this authenticate method somewhere it is calling the tree user
8:07:38
method okay so from the username password authentication token from here whatever we are getting from the
8:07:44
manager in the provider layer this is our provider this is going to help us to authenticate this particular
8:07:50
authentication object to validate this particular authentication object this object it is taking it is getting
8:07:56
uh it is typecasting that particular object and it is getting the username password authentication token and also it is
8:08:02
getting the username from that what is this username it is just retrieving the username right over here that's not a problem
8:08:07
once it does it it is calling the retrieve user method and the retrieve user method is getting you a user
8:08:13
and this user is what the user is the user details right this is the user details
8:08:18
look at the type it's a user details so the retrieve user method gets a user details
8:08:24
but this authenticate method returns an authentication object so this conversion this user this user
8:08:30
user is user details type right so user details to authentication conversion is
8:08:36
happening where if you go and see the return the return statement of this where it is returning
8:08:42
so let me let me just check this where it is returning try catch try catch um
8:08:49
let's go down there we go create successful authentication here it is getting us the user object
8:08:55
click over here this is the same user object this user object has been defined here don't look at this
8:09:00
see this user has already been initialized again right here inside the try block whenever we call the retrieve user
8:09:06
method now we retrieve the user over here and this user and right now they're
8:09:11
passing it to a method if you go to all the way to down they're passing it right here and they
8:09:17
are creating a successful authentication so if you want to see the implementation of this create successful authentication
8:09:23
which text that user object which is a future details type if you're gonna go over there then you
8:09:28
can see right here from here they're creating a username password authentication token
8:09:34
they are getting the token objectives right here which is a type of username password authentication token
8:09:39
so they are getting that object they are converting i mean they are constructing the username
8:09:45
password authentication token which is an authentication type okay authentication implementation is
8:09:50
username password authentication token this is the object we have to return right that object they are constructing
8:09:56
right here by getting the data from principal user and authentication there with this
8:10:02
particular username password authentication token they're giving a username they're giving their credential
8:10:07
and of course they're giving the authorities and then they're constructing the result and they're returning this
8:10:13
result and these result only this result is what type this result is what type see over here
8:10:19
this is of username password authentication token type this is the authentication object right authentication is the super class of
8:10:25
this so that's what the authenticate method right over here
8:10:30
this particular method is returning what hover over here this is returning authentication object so this particular authenticate method
8:10:37
the default this is the default provider by spring this authenticate method is returning you the authentication object right
8:10:44
so this authentication object will right now go back to the manager and manager will get the result and you
8:10:49
know that this is going to return this result right here and you will be getting the authentication object back to the filter
8:10:55
that's it right so sometime they do a trick because they want to test like you know
8:11:00
do you know what is the what is the default provider or authentication provider that
8:11:06
that you know that spring framework used because by default we know about the data authentication provider retrieve user method
8:11:12
but they want to check do you know the default provider name don't no need to remember the provider
8:11:17
name tell them that you know i want a system and i want to show you that particular code i don't remember the class name just
8:11:23
open you know provider manager do a control safety and open the provider manager
8:11:29
provider manager and this is your provider manager go to the authenticate method which is
8:11:35
going to be called by your filter and in this authenticate method they are calling the authenticator
8:11:41
authenticate method of a valid provider just right over here go to the implementation look for the
8:11:46
particular class which comes from a dow package and this is the one abstract user database authentication provider
8:11:52
and this provider only has a authenticate method which internally calls the retrieve user
8:11:57
method of data authentication provider which is the implementation of this abstract class right and in this method they are
8:12:04
getting the user back the retrieve user will do a you know a service call it is
8:12:09
basically going to use the user data service by the help of the dao authentication provider and will help you to get a user
8:12:16
data subject that you will be getting over here further you are passing that user details object
8:12:21
if you go down right over here and you are constructing with those with this details principle
8:12:26
authentication and user from this you are retrieving the username password and the roles and you are creating a successful
8:12:33
authentication which is basically authentication object and the way you are creating the successful authentication
8:12:38
by creating a username password authentication token as simple as that you are creating the object just right here
8:12:45
and then you are returning that particular this particular method is returning that particular object so right now
8:12:50
your method which is uh authenticate method is returning your authentication token which will be further used by the
8:12:57
provider manager which is basically your provider and then this particular object this authentication object will be
8:13:03
go back to the authentication filter and right now authentication filter will give back the object is right here
8:13:08
then the do filter method who is the super class of this the do filter method this abstract
8:13:13
authentication uh processing filter which basically calls the authentication method the flow will go to there do filter
8:13:20
method and in the do filter method here it is calling the attempt authentication you will get the
8:13:25
authentication object back then you know that with a soft when a successful authentication happens
8:13:31
right over here the successful authentication will happen and it is going to store that particular
8:13:37
auth result which is basically the authentication object that object that will be stored inside the security context folder which
8:13:44
will be further used and checked by a persistence context filter to check
8:13:49
or to determine whether the user has already been authenticated if authenticated no need to authenticate
8:13:54
again and we will get the authentication object from the session or from the cookies okay
8:14:00
because not only this stores the object inside the security context holder also the same object auth result which
8:14:06
is a valid authentication token also gets stored inside the cookies or the session of the particular user
8:14:12
object right so that whenever a request comes we will get this author result will verify it that whether this cookie has
8:14:18
been validated or not is validated no need to validate again main you are authenticated enjoy right hopefully i have borrowed
8:14:26
you enough this is the last thing i still have a lot of things to you know show you
8:14:31
but not not right now i'll give you sufficient time to you know to digest all these things
8:14:37
and then you don't need to do anything guys just open your sds or open your ide whatever i have
8:14:44
explained you just look at those things and i'm sure by the end of the video by the end of the lesson by the end of the day
8:14:51
you will be good and if you are if you have made it so far i want to say thank you thank you very
8:14:57
very much for you know practicing with me and you are the best okay yeah
8:15:04
this is avalash signing off all right so that's it for this particular episode in the next episode
What’s next?
8:15:10
we will learn more about the filters this course is not end here a lot of people ask that
8:15:15
avilash uh is this the end of this course well i know this much okay and i'm giving you
8:15:23
this much so how can you how can you think that this course is over
8:15:29
so maybe you know whatever i know i'm just distributing you but you have you have a lot of different
8:15:35
option or source to understand and learn things maybe you can go to some other website maybe you can go to
8:15:42
you know different blogging site maybe you can talk to your seniors your lead your architects
8:15:47
they will be able to help you to know more and more about the framework and the spring security stuff but i will
8:15:53
be creating a lot more videos on spring security and that's gonna be coming up next and uh you know what i'll be trying to
8:16:00
give as much things as i can because you know i know it's a very vast framework and
8:16:06
the filter is something that we'll be discussing next and after that we'll be having lot lot more different
8:16:12
things like configuring spring mbc and hibernate and for our persistence layer we'll try to use hibernate
8:16:18
and also i'll be talking about how to do user lockout how to lock a particular user after
8:16:24
three or four bad attempts or how to use two-factor authentication in your spring security
8:16:29
how to use zwt how to work with oauth how to work with rest web services and
8:16:34
how how can you secure your rest web services all those things will be very very simple if you have understood till now
8:16:41
okay if you understood till now you are all set man i mean you are going to implement all
8:16:47
sort of things by yourself even so till this much the concept was important after that
8:16:53
there will be so much implementation we'll just see some real-time uses of different things but those things will be very much
8:16:59
understandable if you if you are clear till now so take some time do practice i'll see you in the next
8:17:06
videos maybe i'll give you a tons of different things on spring security and i'm gonna keep talking about spring
8:17:11
security even more and more and of course there are a lot of important things pending and i will be covering them
8:17:17
but your journey does not stop here you have to go here and there and look for different things on spring security
8:17:24
if you found anything new let me know let my community people know i don't know everything and i don't have
8:17:30
any problem to say that particular thing i know as i said only this much maybe 10
8:17:36
or 20 percent of this entire framework so keep exploring keep learning and keep sharing so i'll see you guys in
8:17:43
the next video till then bye bye take care and happy coding see you guys
8:18:02
[Music]
