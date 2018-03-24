This page is more like a record of my thought process. Before I say anything, it's recommended that you read these two articles.

- [Android Development Culture. The Document. #qualitymatters](https://artemzin.com/blog/android-development-culture-the-document-qualitymatters/)
- [Guide to App Architecture](https://developer.android.com/topic/libraries/architecture/guide.html)
<br/>

# Background
As usually the first developer, I like to make my first step right. That means I'd like my codebase to survive through time. Never want it to become smelly after code size grows, number of features grows and team size grows. Also would like to prevent reinventing the wheel because at the moment, I'm the ONLY developer.

# Technical Decision for android development

### Favor MVVM over MVP
Usually MVVM pattern requires less code and you can centralize the code of UI update. By writing less code you probably also write less methods (65K method count limit). Besides, observer pattern is so great.

### Dependency Injection is recommended
I definitely recommend using dependency injection with your codebase. The more you are used to it, the more decoupling of the code you provide. It also makes testing code components very delightful. So far Dagger2 is the most light weight framework for android development.

### Favor Butterknife over DataBinding
Here I assume you can't stand findViewById instantiation like me. Butterknife is much more light weight than DataBinding. It won't let you write any application logic into your .xml layout files and it increases app size much less than DataBinding. Of course, it's a different story if you already embrace Kotlin then you don't need them at all.

### Glide over Picasso
Even though Glide's size and method count is bigger than Picassos, it uses almost only 50% of Picasso's memory consumption. In this case I prefer Glide.

### Give Moshi a try (JSON parser)
If you are already a fan of Retrofit + OkHttp, Moshi probably is your best choice because they're all supported by square. GSON is the most popular among android community. Jackson is the most powerful, has the best performance but with the biggest size. Moshi has the least method count and performs a bit better than GSON (winner).

### You don't really need RxJAVA, it depends
Reactive programming is very powerful yet requires deep learning curve. Plus the size of framework is so big. If you don't need any of **_call chaining mechanism_**, all your app does is making the call at beginning then showing the info to users, you really don't need RxJAVA.  p.s. I don't recommend using RxJAVA and DataBinding both together you will only get a fat app.

### Separate debug tool dependencies from your release build
Why? Because of method count.

### Please turn on ProGuard for your release build
You know why. Don't be a lazy ass.

# Team Environment
Please set up development standard as early as possible. It's gonna be a win-win for the company and the individuals. It can also speed up learning process for late comers.

### Testing and TDD
I personally don't like to work with someone who don't write test code. Unit test is the minimal requirement of testing. Having dedicated QA doesn't mean you don't need to write test. Test your own code first !

### Static Code Analysis
By setting up coding rules and make everyone follow the rules, you get a healthy-beautiful-same-standard codebase.

### Continuous Integration and Automation
Leave everything that a computer can do for you to computers. Make sure everyone knows how to create a successful build. Otherwise, [shoot them](https://www.youtube.com/watch?v=1EGk2rvZe8A).

### Pair programming and Code Reviews
The most practical way to keep everyone on the same page.

