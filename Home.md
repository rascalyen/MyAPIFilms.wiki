Here's more like a record of my thought process. Before I say anything, it's recommended that you read these two articles.

- [Android Development Culture. The Document. #qualitymatters](https://artemzin.com/blog/android-development-culture-the-document-qualitymatters/)
- [Guide to App Architecture](https://developer.android.com/topic/libraries/architecture/guide.html)
<br/>

# Background
As usually the first developer, I like to make my first step right. That means I'd like my codebase to survive through time. Really don't like smelly codebase after code size grows, number of features grows and team size grows. Also like to prevent reinventing the wheel because at the moment, I'm the ONLY developer.

# Technical Decision for android development

### Favor MVVM over MVP
Usually MVVM pattern requires less code and you can centralize the code of UI update. By writing less code you probably also write less methods. (65K method count limit)

### Dependency Injection is recommended
I definitely recommend using dependency injection with your codebase. The more you are used to it, the more decoupling of the code you provide. It also makes unit-testing code components very delightful. So far Dagger2 is the most light weight framework for android development.

### Favor Butterknife over DataBinding
Here I assume you can't stand findViewById instantiation. Butterknife is much more light weight than DataBinding. It won't let you write any application logic into your .xml layout files and it increases app size much less than DataBinding.

### Glide over Picasso
Even though Glide's size and method count is bigger than Picassos, it uses almost only 50% of Picasso's memory consumption. In this case I prefer Glide.

### Give Moshi a try (JSON parser)
If you are already a fan of Retrofit + OkHttp, Moshi probably is your best choice because they're all provided by square. GSON is the most popular among android community. Jackson is the most powerful, has the best performance but with the biggest size. Moshi has the least method count and perform a bit better than GSON (winner).

### You don't really need RxJAVA, it depends
Reactive programming is very powerful yet requires deep learning curve. Plus the size of framework is so big. If you don't need any of call chaining mechanism, all your app does is making the call at beginning then showing the info to users, you really don't need RxJAVA.


### Pending...

