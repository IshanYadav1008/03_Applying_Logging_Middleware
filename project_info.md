#                    Applying Middleware Function Logging Request
#                    ============================================

* Previous Project "02_Applying_bcrypt_for_password" To be coutinue......

* Ab hum apne '02_Applying_bcrypt_for_password' project ko continue rkte
  hue es project mai new functionality add krenge:

* Es project mai hume sabhi request keliye logging krna hai yaani kab konsa
  URL hit hua uska time show karwana hai toh uske liye hum middleware function
  impliment krenge.

================================================================================

1. Lekin hmara ye project bhi filhal yhi "02_Applying_bcrypt_for_password"
   project hai mtlb same hai kyuki humne copy kiya hai bas naam hi toh 
   folder ka change kr diya hai usse project thodi naa change ho jayega.

  Agr hum apne es project mai koi change krke ise deploy krenge toh ye GITHUB 
  pr same es '02_Applying_bcrypt_for_password' waali repo mai push ho jayega.

  Lekin hum aisa nhi chahte hume ise alg se push krna hai.

* Toh iske liye sbse pehle hume es project mai se '.git' folder ko hatana pdega
  kyuki abhi .git folder same hai, es project k liye hume new .git folder banana 
  hai toh pehle old waale ko remove krna padega.

  Toh uski command hai:

Command:
--------

=> rm -rf .git

=> git status

fatal: not a git repository (or any of the parent directories): .git

* Toh ab .git folder hat gaya hai yaani ab ye git repo nhi hai toh hum ab ise 
  starting se ek new git repo banayenge.

<------------------------------------------------------------------------------>

* Ab hum apne es project ki git repo banayenge:

Commands:
---------

=> git init

=> git status

================================================================================

2. Lekin hume apne es project ke liye new DB chyiae toh uske liye ab hum
   kya krenge:

   .env file mai jayenge.

=> .env  // Or isme last mai ye name ('03_Logging_Middleware') add kr 
            denge.

# URL of Local MongoDB Server
MONGODB_URL_LOCAL = mongodb://localhost:27017/03_Logging_Middleware

================================================================================

3. Let suppose hume middleware implement karna hai, toh middleware implement 
   karne ke liye middleware function hum logon ko banana padega:

* Ab middleware function kya karega ? Let suppose hum kya karna chaa rhe hai
  ki hmara jo 'node_hotels' application hai hmara toh usmei jitni bhi request
  jaa rhi hai vo saari requests 'log' ho jaaye.

  Logging ek tarah ka bhut hi impotant feature bol le yaa important implementation
  keh le. Jab bhi hum real world application ki baat kre toh usmai logging jaror
  hota hai.

* Ab logging ka kya mtlb hai ? Ki kis date or time pr konsa user loggin kiya. 
  Yaani konsa user us particular time pr us site pr register hua.

  Or generally hum usko log requets bolte hai. Toh logging es tarah ka tool hai
  jisse hume ye pta chlta hai ki, es time pr itne user humre system pr hit kiye
  yaani loggin hue yaani aaye, toh ye saara ka saara data hume pta chalta hai.

* Toh hum loggin kaise define krte hai ? Ki kis time pr konsa user hit hua hai.
  Toh hum ye cheezen login krna chaa rhe hai yaani ki print krna chaa rhe hai.

<------------------------------------------------------------------------------>

* Toh hum 'server.js' file mai ek middleware function define kar rhe hai.

server.js file code:
--------------------
// Middleware function:
const logRequest = (req, res, next) => {  
    console.log(`[${new Date().toLocaleString()}] Request Made To: ${req.originalUrl}`);
    next(); 
}
app.use(logRequest);   // Or aise humne ye middleware sabhi routes pr apply
                          kr diya.

<------------------------------------------------------------------------------>

* Ab es middleware ko hum 2-tarah se apply kar sakte hai:

1st Aise:

server.js file code:
--------------------
const userRoutes = require('./routes/userRoutes');
app.use('/user', logRequest, userRoutes);

* Es tarah se ye middleware user ke sabhi routes pr apply ho jayega.

<------------------------------------------------------------------------------>

2nd Aise:

server.js file code:
--------------------
app.use(logRequest);       

* Toh es tarah se ye sirf 'user' nhi or bhi kisi model ke routes honge
  toh un sabhi routes pr ye middleware apply ho jayega.

***IMP*** Toh yhi wala method apply krenge.

<------------------------------------------------------------------------------>

app.use(logRequest); => Ye line Express ko bta rhi hai ki ye middleware humne saare
                        routes ke liye implement kiya hai. 

next() => Ye jo hota hai, ye Express ka callback fn hota hai jo ki signal deta hai 
          ki hmara middleware fn complete ho gya hai, ab hum aage ki process ko 
          continue kre.

================================================================================

4. Ab hum POSTMAN pr jaa kr check krenge:

* Signup hum kr chuke hai.

* Ab login krenge:

=> 03_Applying_Logging_Middleware   => user_login_log => POST => URL 

=> http://localhost:3000/user/login => Body => raw => JSON => 

{
    "username"          : "ravi",
    "password"          : "12345"
}

=> Send

O/P:
----
{
    "message": "Login successful",
    "user": {
        "id": "69439f475b35ed094a734fb7",
        "username": "ravi"
    }
}

* Ab hum terminal pr jaa kr apne node.js server ko dekhenge, toh hume
  niche waala response dekhai dega:

=> [12/18/2025, 12:10:39 PM] Request Made To: /user/login

* Hume 'Date' or 'Time' dono show ho rhe hai or kis URL ke hit karne 
  par ye bhi.

================================================================================

5. Ab GITHUB pr jaa kr new repo create krenge:

Ab local git repo ko remote se kaise connect kare ??

jaise GitHub se kyuki hume hmara code ab online kahi par rakhna 
hai or uske liye GitHub ek free hoisting service provide krta 
hai code ko save or manage karne ke liye:
   
STEPS:
------
=> google => github => signin => email
                                 password

* Ab hum ek new repo banayenge:
-------------------------------

=> new repository => Repository name => 03_Applying_Logging_Middleware.git 

=> public => create repository

Command:
--------
git remote add origin https://github.com/IshanYadav1008/03_Applying_Logging_Middleware.git

* Ab hmri local repo, remote repo se connect ho chuki hai.

================================================================================

* Ab hum apni local repo ko push krenge:

Commands:
---------

=> git add .

=> git commit -m "Applied Logging Middleware to show Date and Time stamp for all routes"

=> git push origin master