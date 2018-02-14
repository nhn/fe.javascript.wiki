# Three years old open source won 3,000 GitHub stars in a week

![image](https://user-images.githubusercontent.com/1215767/36087540-374a3d9a-1016-11e8-9922-d68dc3d3c426.png)

## # A Quiet Open Source

The [TOAST UI Editor][editor] is a project that has been around for three years, with its first commit in March 2015. I went to work on December 30, 2017, to release version 1.0 of this project and publish it to [npm][npm]. At that time the repository was as quiet as the air of the office at the end of the year. **It received exactly 160 [GitHub][github] stars for three years, and PR was hard to expect.** An issue posted once in several months, It seemed to try to say "This project is open source.".

No surprise. Even from [Google](https://github.com/google) and [Facebook](https://github.com/facebook), there are open source projects having no contributors. And we are used to using *GitHub* as our free git repository. Aren't we? I guess some of you may have experienced disappointing as your precious open source went to nothing but void.

I wrote this article to share my experience of last month hoping you can make your open source project full of contributors.

## # Dooray! Beginning of The TOAST UI Editor

![image](https://user-images.githubusercontent.com/1215767/36087552-4cd86024-1016-11e8-86b3-0adc252bd2a2.png)

Let me start with a story about **[Dooray!][dooray]** the beginning of the **TOAST UI Editor**. **Dooray!** is a collaborative tool provided by [NHN Entertainment](https://www.nhnent.com/), my company. You know, the text editor is important in the user experience of collaborative tools. *Markdown* mode for writing document productively that is familiar to developers, and *WYSIWYG* mode for collaboration with people not familiar with *Markdown* was needed. In addition to those, There were requirements for the mergeable cell table, code block UML & chart and etc. Of course, there were already many great editors. But none of those has been designed as **Extensible Markdown WYSIWYG Editor** in mind to meet our requirements. It was the beginning of the **TOAST UI Editor**. If you get interested in **TOAST UI Editor** while reading this article, then you will want to look around **Dooray!** too. I bet you like it as well. :)

The **TOAST UI Editor** that we started developing was soon being used for the other in-house services, so we kept improving it into a separated project. We use *Github* as our repository, so we put it on *Github*, and it starts to look like an open source.

## # No README, No Contributors

As we have continued to develop *TOAST UI Editor*, it has become more open-source-ish. However, despite nearly three years, we had been developing the editor, there were only a few issues or PRs. It was inevitable as the documents were poor (still not enough) and the **README was not attractive at all**. No wonder nobody was interested. There was always a feature roadmap to be done and tons of bugs to be fixed. Writing documents had always been low on the list. Just a few simple tutorials and API documents were written for developers who needed those in-house.

Imagine you're going to take over a project, you will probably ask your predecessor for the documents. And what if your predecessor threw you only source code but nothing? It's so obvious I can imagine your face. The same is true for open sources. Actually, they need more documents since contributors can't see you in person unlike you can talk to your predecessor.

**README** describes the essence of the project, **DEMO** ready to use, **Examples** to be the first step in various requirements, **Tutorials** to help start, and so on. If you miss any of the various documents, users will give up your project. There were reasons the *TOAST UI Editor* project had empty PR tab
 
> Pushing out source code doesn't make your project an open source

Ok. then you spent the amount of time on many documents. That's nice. But you shouldn't expect visitors to read every document you have written. Most visitors will simply scroll down about two times on **README** and leave if they are not interested.

Among the documents, README plays the most important role. **README should provide the reason why developers would want the project.** It is not enough just to list several documents. You, me, every developer are lazy.  So if you want the visitors to be interested in your repository, README is what you should make an effort.

![image](https://user-images.githubusercontent.com/1215767/36087572-6415c0f6-1016-11e8-87dd-5f375f91407b.png)

*Github Stars* are actually nothing but bookmarks for visitors. But the number of GitHub stars tells you how much visitors are interested in your open-source. More importantly, **GitHub Stars give visitors an index of how useful and reliable your project is**. The tables below are the number of stars and unique visitors I recorded before and after I published the *TOAST UI Editor 1.0*. There were no features added or design refreshes. As there were only update to documents and demos besides some refactoring, the following numbers can be considered entirely from changes in documentation and demos.

![image](https://user-images.githubusercontent.com/1215767/36103268-3882a68e-1052-11e8-947d-0c2da93458e3.png)

![image](https://user-images.githubusercontent.com/1215767/36103286-4ac82ecc-1052-11e8-87d0-ba3c2dddadb5.png)

It could be better if we have a record from the start of the project. Actually, the number was recorded to see trends personally. I can't help this. So, now let's look at the numbers. Before the updating documents, about 4% of all visitors gave the star. Surprisingly, after updating the documents, about 20% of the total visitors gave the star. **By updating the documents and demo, this project had received almost five times more stars from visitors.**

Everyone says that the **README** is important. But who knew it would make this huge difference? I was also surprised to see this. If you want to have contributors on a project, you should write a nice beautiful **README**, more than anything else. You can easily find articles about how to write a nice **README* on google. It is also a good idea to study the README in other projects listed on [Awesome Readme](https://github.com/matiassingers/awesome-readme).

## # Spread A Word on Community

If you worked hard on the documents, it is time to **let people know your project.** Of course, it would be best if someone else spread a word about your project instead of you. But you have to start it yourself. Your project is not linked from anywhere, it won't be shown in Google Search. Nobody knows if your project exists.

Every little help. Tell your project every chance you have. Answer the questions on the [StackOverflow](https://stackoverflow.com/) and [Quora](https://www.quora.com/), talk to people in [Facebook Group](https://www.facebook.com/groups/), submit a link to [HackerNews](https://news.ycombinator.com/) and [Reddit](https://www.reddit.com/), and ask [Newsletters](http://javascriptweekly.com/issues/368) to post your project.

But, do not spam blindly. The communities and the media have different personalities. Spamming your project without understanding them may cause your posting deleted or simply ignored. In the worst case, you may be banned from the communities or your project may get a bad reputation. Be active in the community to understand them. **Knowing communities is not just for PR. What you learn from them will help your projects too.**

> Engaging your customers in your work is the best way to get loyal customers.

One day a salesman told me. I agree one hundred percent on this. And I think we should do the same for our work. You can also ask the communities to help you with your project, as well as tell them your project.

As I updated the *README*, I asked them to review the document. And Thankfully two were sent a pull request to modify the *README*. And thankfully, they sent a PR after reviewing the *README*. I'm sure the two of them are more interested in our project than any other visitors.

![image](https://user-images.githubusercontent.com/1215767/36087593-8c132742-1016-11e8-956e-b0e0378731d6.png)

## # Learn GitHub

**GitHub** is the best place to get your contributors. If your project is on **GitHub**, don't look too far away, and learn more about **GitHub** first. At the top of **GitHub**, you can always find a menu that follows you around with a cute octocat. Explore is what we should pay attention to.

The Explore page introduce useful and interesting projects. Take a look at what kind of project are there, what are the pros/cons of it, and how the current trend is going. **Here you can learn what you need to do to make your project better.** If you haven't seen Explore page yet, it's time to check it out.

![image](https://user-images.githubusercontent.com/1215767/36087612-a35f6ea6-1016-11e8-91e5-a16df9463f0b.png)

**It also gives you an opportunity to showcase your project to [24 million GitHub users](https://octoverse.github.com/).** That's why you should maintain your open source project to GitHub instead of elsewhere([GitLab][gitlab], [BitBucket][bitbucket], etc). Other services are also great, so don't get me wrong. I have been using BitBucket for a very long time to manage personal projects privately. GitLab has really nice features which are a more satisfactory for me over GitHub has in recent years. However, **the open source projects must be maintained on Github to get visitors from Explore.**

When you view this page, you will see the [Collections][collections], **Topics**, and **Trending** each of those are listing open source projects. Among them, the ones you should pay attention to are Trending and Topics.

### ## Get on the GitHub Trending

**Trending** shows popular open sources by language and date range, regardless of the total number of stars. The open sources in Explore main are projects have the highest number of stars in all languages this week. Getting up here would be really hard. But you don't have to give up. Narrow the language and date range, then look at the projects  in the lower ranks. There will be a realizable number which your project can also reach.

It means if you can collect that number of stars, your project can be on the list too. Don't be disappointed. Your project will still get additional visitors, even if it is not as good as the top rank. Now bring in every community you are in to gather the stars.  If you released a new project or added features to the project, it is the perfect time to do so.

![image](https://user-images.githubusercontent.com/1215767/36087623-b3865bbe-1016-11e8-855b-5cab03308a98.png)

The chart above is a breakdown of visitors at GitHub Insight after I spread a word in communities on Jan. 10. Referring Sites in GitHub Insight gives two weeks total values, so you need to make some calculations to get the numbers you want. On January 10, almost all visitors are coming from communities I wrote my own. A small github.com part in the chart shows TOAST UI Editor was listed in the Trending from day one luckily. The next day, January 11, GitHub already occupies half. It is important to be on the Trending thus much.

![image](https://user-images.githubusercontent.com/1215767/36087633-c0268cea-1016-11e8-8db8-aa3e70754201.png)

The next day, on January 12, The TOAST UI Editor recorded the **#1st Trending Today**. Most of the visitors came from GitHub. From this day on, the visitors coming in from the posts I wrote myself in the community are decreased considerably. On the other hand, as visibility increases, visitors were appearing from unexpected referrers. 

![image](https://user-images.githubusercontent.com/1215767/36087646-cd953034-1016-11e8-9ecc-35a7c1ca913e.png)

The following day, Jan. 13, most visitors came from GitHub, just like the day before. The TOAST UI Editor recorded 2,000 stars on this day, four days after it was posted on the communities. Although the growth has decreased since then, a month later, GitHub Trending is still bringing in new visitors. If you believe your open source is cool, you must make that on GitHub Trending.

### ## GitHub Topics

![image](https://user-images.githubusercontent.com/1215767/36087661-ddf21e56-1016-11e8-8fe6-fb1cd510651a.png)

Topics show projects in order of the number of stars in a topic. It means once your open-source has enough stars, your project can still get visitors through Topics, even if your project is unlisted from Trending. There are not as many visitors as from Trending. But it is still worth.

I saw many projects have no Topics. Look for an image below to see where you can set up Topics in your project. You can set up any Topics you want. However, GitHub manages a list named Featured Topics. Therefore, it is better to choose the relevant topics from the Featured Topics to get more visitors.

In addition, the number of stars needed to be listed on top varies significantly depending on the topics. Let's take a look at the Topics and choose topics those are not too competitive. For example, the TOAST UI Editor is being pushed out of the ranks in javascript topi. However, they are ranked 10th in the markdown topic.

![image](https://user-images.githubusercontent.com/1215767/36087668-e830327c-1016-11e8-886a-57d13e59efdb.png)

### ## Project Description

Let's find the Description in the image above again. What sentence would you like to put here? I had written a description as a long version of the title. Now let's look at the image below. 

It is what the TOAST UI Editor looks like on Trending and Topics. There is an organization, a name, an icon and a description and so on. Let's look at it from the point of view of visitors. The only useful information there to determine whether to see more or not is the description. The description should be the best single line to describe the project.

![image](https://user-images.githubusercontent.com/1215767/36087678-f89a5926-1016-11e8-9448-fd21ac99e5a2.png)

## Final word

The tips I share in this article (writing documents, being active in communities, and utilizing GitHub's tools) will help you to make your project better as an open source not only just getting stars. It doesn't mean those tips can make your project popular without the value of your project itself. In fact, those can't do that happen. I hope this writing can help you to find contributors your project deserves.

Finally, I think I'm writing this article because my predecessors([Shiren](https://github.com/shiren), [JungHwan](https://github.com/junghwan-park)) did a great job for the TOAST UI Editor. Last month I had a truly special experience as a developer. I would like to thank FE Dev Lab and Dooray! Team for all your support!

ps1. If this article is useful to you, don't forget to clap. and hit a star to [TOAST UI Editor][editor] too.

ps2. [Dooray!][dooray] is currently free for less than 100 users. You can work with the TOAST UI Editor on it.

[github]: https://github.com/
[trending]: https://github.com/trending
[topics]: https://github.com/topics
[collections]: https://github.com/collections
[gitlab]: https://about.gitlab.com/
[bitbucket]: https://bitbucket.org
[explore]: https://github.com/explore
[editor]: https://github.com/nhnent/tui.editor
[dooray]: https://dooray.com/ 
[npm]: https://www.npmjs.com/package/tui-editor
[felab]: https://github.com/nhnent?utf8=✓&q=tui&type=&language=