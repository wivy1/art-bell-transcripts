**Program:** Midnight in the Desert  
**Date:** 2015-08-26  
**Host:** Art Bell  
**Guest:** Marcus Hutter  
**Topics:** Artificial Intelligence, Machine Consciousness  

[00:00:00] Art Bell:  
From the high desert and the great American Southwest, I bid you all good evening, good morning, good afternoon, wherever you may be around the world. Every single one of those time zones around the world covered by this program, Midnight in the Desert. I'm Art Bell.

Now, it's going to be a fascinating evening. We have a professor here all the way from Australia, and it's going to be all about artificial intelligence. Rules for our show? Not a lot of thinking there. They're simple. There are two of them: no bad language and only one call per show. Very simple.

Well, okay. So, not a lot of news. Well, there is a lot of news in a way, I guess. You heard about the two former co-workers killed on live TV. I guess it's a reality world we live in now, huh? So this killer kills his former colleague- colleagues, and then posts the video on social media. Only in this day and age, huh? He described himself as a human powder keg, was just waiting to go boom. Well, he went boom. Horrible day for two former co-workers at a TV station. I mean, just horrible. And the Dow Jones Industrial Average, finally up 600 points on Wednesday, so everybody went. Looks like China may not. Ah, but wait. The guys who watch this say no, not too quick. Nice 600 points, but there may be some very very difficult days ahead. Not for us though. We've got a fascinating night tonight. Marcus Hutter is a professor in the RSCS at the Australian National University in Canberra, Australia. He received his PhD and BSc in physics from the LMU in Munich and a habilitation, MSc and BSc in informatics from the TU Munich. Since 2000, his research at IDSIA and now ANU is centered on the information-theoretic foundations of inductive reasoning and reinforcement learning, which has resulted in over 100 publications and several awards. His book Universal Artificial Intelligence, published in 2005, develops the first sound and complete theory of artificial intelligence. He also runs the Human Knowledge Compression Contest, offering winners a prize of, get this, 50,000 euros. 50,000 euros, and we- I guess we'll soon find out if that has yet been claimed. So you know somehow that one just isn't Professor Hutter. It's just not good for a professor. So we'll hold that one. We'll give Professor Hutter something else like this, for example. Professor Hutter coming up from Australia in a moment. It's an amazing world when you can interview somebody like they're in the studio, but they're on the other side of the world.

[00:02:51] Art Bell:  
By the way, I've got a few people I want to thank. I want to thank Telos, Joe Talbot, for the great audio. Keith Rowland, my webmaster. Heather Wade, producing. StreamGuys, distributing. LV.net, getting it there. Sales, Peter Eberhardt. TuneIn Radio. And of course, I've been forgetting Lee Ashcraft, Dark Matter News. How could I forget Lee?

And for tonight, Ben, this one's for you. For Ben Gardner, very good friend of mine for well over 30 years, who passed during the night. Rough stuff indeed.

All right, all the way across the world, we reach now to Professor Hutter in Australia. Professor, good afternoon there.

[00:03:00] Marcus Hutter:  
Hello, Art. It's a pleasure to e-meet you and to be on your show.

[00:03:05] Art Bell:  
Well, it sure is good to have you. I have wanted to do a show on artificial intelligence now for a very, very long time, and obviously you're qualified. I could barely get through your bio.

[00:03:18] Marcus Hutter:  
I extra sent you a short one. Not the 30-page version.

[00:03:22] Art Bell:  
It is. It is good. You're right. It's good and short, but some of it would require explanation, I think. Actually not, I guess. Reinforcement learning, inductive reasoning, and reinforcement learning. Interesting. All right, so I'm not sure where we begin, but at the beginning of what you've said here is where I'm going to start, and that is how is you know you were promised years ago, Professor, robots, and they would be doing our dishes and housework by now. They're not around. Kind of likewise with AI. We've been talking about it for so long now. How is it evolving?

[00:04:03] Marcus Hutter:  
Yeah, it's indeed true that the talk about that AI will come is already very old. So, I mean, even before the advent of computers, people thought about intelligent machines. But then, when the first computers came, it became more a reality, and some researchers promised, okay, it only will take 5 or 10 years in the 1950s or '60s, and we will be there. And now we have the twenty-first century, and we are still not there. But there is progress, and if you see all the inventions we have made in the last 50 years, so I mean, best chess players are now computers and not humans anymore. Then we have speech recognition, which works now pretty well. I mean, think about Siri - not as well as we humans can do it, but well enough to be useful. We have self-driving cars now, so we have all kinds of things which came out of you know decades-long research. So there is progress, but we don't have yet the generally intelligent machines on a human level. That's right, but just because we didn't succeed in the last 50 years doesn't mean that we could not succeed in the next 50 years, right? Some things take time, and given the progress, admittedly in a sense of slow progress, although on a cosmological scale it's a fast progress. Yeah, we're on the right trajectory.

[00:05:33] Art Bell:  
All right. How? But you mentioned Siri. How advanced is Siri?

[00:05:43] Marcus Hutter:  
So that's an interesting question.

[00:05:47] Art Bell:  
Hmm.

[00:05:48] Marcus Hutter:  
So the interesting thing is that many things we believed to be very hard to achieve in AI, so things we thought you know, require a lot of intelligence and therefore should be hard to solve, turned out to be rather easy. I don't want to oversimplify, but one of the first big successes was Deep Blue, playing chess on a grandmaster level. And I mean, chess was the Drosophila par excellence for intelligence. And so this problem has been solved only 20 years ago. On the other hand, simple things like speech recognition, right? Every child with you know five years of age or so can understand speech. Took much longer to solve or get algorithms which work reasonably well. And so your question was how complicated this algorithm is. Yeah, it's hard to put a number on it. But so it turns out that the good old-fashioned approach to AI, where you design a system particularly to solve a certain problem, has limitations. I can come to the details later. And the more modern approach, which is called the machine learning approach, where you design actually in a sense a very dumb system, like a baby, and then you train it to learn or acquire a certain skill. So that this approach is much more flexible. And it works much better.

[00:07:09] Art Bell:  
Is that really the- is that the right word, Professor? "Train it." That implies the learning process.

[00:07:17] Marcus Hutter:  
Yes, exactly. So we call it training data. We have training data, and then we have to test data to test the system. So that's a technical expression for it. And so these modern speech recognition systems are so-called. I mean, they're different kinds, but popular one is so-called hidden Markov models, which is just a certain statistical structure. And then you give the system a lot of training data, so speech and the corresponding text. And then the system learns to- the correlation between the recorded speech and the associated text. And then once it's trained, you can talk to it in the future, and then it will translate it into text. And there, of course, various variants. So there are systems which work extremely well with small vocabulary and separate words, and for a particular speaker. And if you want to overcome the speaker dependence or the separate word recognition, or you want to have a large vocabulary, then things become more complicated. But the systems get better and better.

[00:08:20] Art Bell:  
Okay. If zero is zero and ten is artificial intelligence, that's a very narrow scale. What is Siri? Scale of-

[00:08:37] Marcus Hutter:  
Well, I could give you a number, right? But give me a little bit more time, and I think we have the time. So it is important to distinguish between systems which solve a very particular narrow task, right? So, for instance, playing chess well, understanding speech, maybe recognizing faces-

[00:08:56] Art Bell:  
Right?

[00:08:57] Marcus Hutter:  
And more general systems which are able to do a wide variety of jobs, like say a household robot, right? You can walk around, yeah, put the dishes in the dishwasher, cook or something, and maybe even drive a car and all these kinds of things.

[00:09:09] Art Bell:  
We wish, yes.

[00:09:11] Marcus Hutter:  
And so we should distinguish whether we talk about narrow AI for particular tasks or general AI like we humans can do. So if we only talk about narrow AI, so we have speech recognition capacity on a scale between 0 and 10, and say humans are maybe 9 or 10 or so.

[00:09:29] Art Bell:  
Okay.

[00:09:29] Marcus Hutter:  
Then I would say Siri is maybe on a level of 7 already.

[00:09:34] Art Bell:  
Oh, but not in AI. You're just talking about speech recognition.

[00:09:40] Marcus Hutter:  
Exactly, only on this narrow task, speech recognition. While for chess, for instance, on a scale from 0 to 10, we are already at 10. But for face recognition, on this scale, maybe we are at the level of 3, maybe. And for car driving, maybe we are also at 3 or 4. And for other tasks like cooking, we are 1, maybe or 2.

[00:10:00] Art Bell:  
Right. Got it. Okay. So, at the moment, what would you say is state of the art?

[00:10:09] Marcus Hutter:  
Can you specify the question a little bit more, or shall I?

[00:10:14] Art Bell:  
Sure. What is the state- the cutting edge of the path toward artificial intelligence? In other words, the best work being done.

[00:10:25] Marcus Hutter:  
Okay, so that requires a long answer. So I could talk about the various application domains where we have made significant progress, and I already mentioned a couple of them, like speech recognition, face recognition, chess, car driving, and so on. So then I could also talk about various approaches towards AI, and maybe I should concentrate first on that. And there is, for instance, the neural network approach, where we are heavily inspired by nature. So the human brain is a neural network. We try to understand it as well as possible, and then simulate something closely or loosely inspired on a computer. That's a huge area across many disciplines, and a lot of progress has been done in this area, and for instance, 2 years ago, the European Union has announced the biggest research project ever in history in Europe. It's 1 billion euro invested in, I think, eighty or so research institutes to simulate a whole human brain within the next 10 years.

[00:11:36] Art Bell:  
Do you think that is possible?

[00:11:39] Marcus Hutter:  
I don't think they will get there within the 10 years. They will make significant progress. Maybe it takes 20 or 30 years. Eventually, I think we will be able to get there. 10 years is a bit over ambitious. Yeah, but I like the goal in principle. So that's the neural network approach. I can talk more about that, but that's actually not my area of research, or I now tell you a little bit about the other approaches.

[00:12:04] Art Bell:  
So, would you say the most interesting AI going on right now, or path toward AI, is probably in Britain, or is it there in your lab?

[00:12:16] Marcus Hutter:  
In Britain?

[00:12:17] Art Bell:  
Yes. Well, you, the European Union. I'm sorry.

[00:12:21] Marcus Hutter:  
It's hard to compare, right? I mean, this project is a 1 billion euro project, and my research area, you know, attracted maybe a couple of million dollars.

[00:12:32] Art Bell:  
I just wanted to give you an opportunity to say we're way ahead here.

[00:12:37] Marcus Hutter:  
What is we? I mean,

[00:12:40] Art Bell:  
Well...

[00:12:40] Marcus Hutter:  
Europe, maybe? Yeah.

[00:12:41] Art Bell:  
Well...

[00:12:42] Marcus Hutter:  
But on the other hand...

[00:12:42] Art Bell:  
Or you could have said I am.

[00:12:44] Marcus Hutter:  
So, my first PhD student worked on this theory of universal AI, which I've developed early this century, and then he co-founded with two other people the company called DeepMind, working both on neural network approach and the universal AI approach. And just last year, this company has been bought by $500 million by Google. So there's also interest, and all my former PhD students and other students get absorbed by Google DeepMind, and they're working there now. So there's also interest in let's call it my approach to AI, and there are, of course, many other approaches to AI.

[00:13:23] Art Bell:  
All right, here's a question for you: Google itself, Professor, is absolutely amazing. Now, it's obviously not AI as in self-awareness or anything, but it's the amount of information that Google has. Some people wonder if that will not eventually just the massive amount of information and processing power eventually lead to some kind of AI. Is that something to think about?

[00:13:57] Marcus Hutter:  
Yeah, well, that's the digital Gaia hypothesis. We can separate it from Google. So take the internet, right? This is billions of interconnected computer.

[00:14:07] Art Bell:  
Oh yes.

[00:14:08] Marcus Hutter:  
Lots of services and virtual agents doing all kinds of jobs in the background autonomously. Of course, much of it is triggered by the user input. But even if all users would stop, you know, a lots of these processes would run out. And the digital Gaia hypothesis is that if you have a structure which is complicated enough, such as the internet, you know, maybe a little bit more, maybe another tenfold increase in computing power or something, then suddenly it will awake. You know, maybe it comes up with a sentence, you know, "I'm thinking, therefore I am," or something like that. Yeah, that is a possibility.

[00:14:44] Art Bell:  
Can you, can you envision that? Is that possible?

[00:14:47] Marcus Hutter:  
Ah, I couldn't rule it out. Yeah, I think that's possible.

[00:14:53] Art Bell:  
Oh well, it's it already to the average person seems a very smart place. And when you talk about a tenfold increase in either storage or information, that's really at the speed we're going, not that much. Actually, we can go tenfold in not very many years, I would think.

[00:15:15] Marcus Hutter:  
Yeah, in 10 years or so.

[00:15:17] Art Bell:  
Wow. Now, of course, there is the traditional people who talk about the marriage of artificial intelligence at some level and robotics. The way it's sounding, AI is going to be ready before the robotics are. What do you think?

[00:15:35] Marcus Hutter:  
Yeah, I think so too. It seems to be very hard to produce very versatile robots with capacity similar to a human, and for many jobs, I mean, you need sort of hands, right? And well, there are robotic hands out there, but then you have the power problem and so on. But I think, in any case, to a large degree, we can separate robotics from AI. I mean, many people confuse it. They ask me, "What do you do?" I say, "I work in AI." "Oh, you build robots?" No, there's a big difference between the brain and the body.

[00:16:10] Art Bell:  
You bet.

[00:16:11] Marcus Hutter:  
You can have physically dysfunctional people like Roger Penrose, sorry Stephen Hawking, and be very smart, right? You don't need a body for that.

[00:16:21] Art Bell:  
Of course.

[00:16:22] Marcus Hutter:  
The same is with AI research. You can do a lot without thinking or doing robotics. And if you need an interface, you can have a virtual agent living in a virtual three-dimensional environment and test your systems. And to coming back to your question, yes, I think the although I'm not so sure, maybe true AI is 30 years or 20 years away, and who knows? I mean, these robots are getting better and better. It's not so clear what we will have first. You know, really versatile robots or super intelligent algorithms, which we can then put into the robots. But in any case, I think for many applications we don't need the robots, right? If you have an interface to your computer and you can talk to a virtual face and ask questions and this system provides services, obviously it can't cook then for you.

[00:17:20] Art Bell:  
Let's try-

[00:17:21] Marcus Hutter:  
That's good enough.

[00:17:22] Art Bell:  
Yes. Let's try a definition here. You said there might be robots, and then superintelligence, perhaps, that you could install into them. The difference between superintelligence and artificial intelligence is what?

[00:17:39] Marcus Hutter:  
Well, many people use these terms in different ways, and artificial intelligence is just in general if you design an algorithm which does something which is traditionally regarded as an intelligent task, like driving a car, speech recognition, playing chess, and so on, and superintelligence is usually used if the system is smarter or does it better than a human. Often, it is used only if the system has also the broad capacities like a human does. I mean, you could say, for instance, that Deep Blue is super intelligent in playing chess because it's better than any human. Sometimes, a super intelligent machine is only called super intelligent if it has a broad range of capacities, not just playing chess but driving cars and so on.

[00:18:32] Art Bell:  
Right, but that I suppose. Although I suppose intelligence could be built into a car itself; it wouldn't need a body to drive as does a human. It could just simply be the car, and we're beginning to get cars that are capable of driving themselves. So,

[00:18:49] Marcus Hutter:  
Exactly, and we have that. And it has just recently been legalized in California, self-driving cars. So this will have interesting consequences. So, for instance, assume you know you can now, or in the next couple of years, you can buy these self-driving cars. They are much safer, and of course more convenient. And you would think, okay, I don't know numbers exactly, but I think there are 30,000 deaths per year in the United States for car accidents. And assume this number gets halved to 15,000. So you save 15,000 lives per year by having the self-driving cars. But what I would expect is that you will not get thanks that you have saved 15,000 lives. You will have 15,000 lawsuits why these self-driving cars have killed 15,000 people, and somehow we have to deal with it, right? Who is responsible then for these accidents?

[00:19:46] Art Bell:  
Well, certainly what we have now, Professor. Although in California, a self-driving car couldn't help but be a big improvement. I don't know if you've been to L.A. lately, but oh-

[00:19:57] Marcus Hutter:  
Yeah.

[00:19:58] Art Bell:  
Bad, bad, bad. All right, back to artificial intelligence for a moment, Professor. Do you envision that artificial intelligence could ever become self-aware? Self-aware - that's a biggie, right?

[00:20:18] Marcus Hutter:  
Yeah, that's a big, deep philosophical question. I could answer, or I have a counter question.

[00:20:26] Art Bell:  
Sure.

[00:20:26] Marcus Hutter:  
How can I be sure that you are self-aware? I mean, I know that I am self-aware, but maybe you are just a machine pretending to be self-aware. Of course, I would not do that because I'm polite, right? Like everybody else.

[00:20:44] Art Bell:  
No, go ahead. By- cast suspicion on me, it's fine.

[00:20:50] Marcus Hutter:  
So what we do is right. We interact with other humans because they behave similarly, and what I believe myself that I'm conscious and have feelings and so on. And these other humans behave similarly. The most natural assumption is that they're also conscious about themselves and have feelings and so on. And let's now imagine we have at some point we have intelligent robots. Take the robot picture because it's so visual and they walk around and they behave intelligently and they feel pain, right? Or maybe they don't feel pain; they just try to avoid dangerous situations, but they act like it. So I think certainly we humans will ascribe them, or most humans would do, that consciousness and feelings and so on. Whether they really have this consciousness or not is a much harder question, which we can talk a little bit about it. Although I'm not an expert on that.

[00:21:49] Art Bell:  
No, but it's very interesting.

[00:21:50] Marcus Hutter:  
One example a couple of years ago, when in Japan and then around the world, the Tamagotchi, you know, this very primitive, simple device where you had to raise, you know, some virtual creature, just a display on a black and white thing, and people got very attached to it.

[00:22:08] Art Bell:  
Yeah.

[00:22:10] Marcus Hutter:  
So I think the same will happen to a much larger degree if we have these intelligent machines. Okay, but I guess your question was about: Are they really sentient? Are they really conscious, or do they just display this behavior?

[00:22:25] Art Bell:  
Or can we even define what? I suppose we must define what consciousness is before we can talk about trying to achieve it. Other than self-awareness, what test might there be for consciousness? Can you imagine one?

[00:22:42] Marcus Hutter:  
The only test, not the only test, but one test is well similar to the Turing test, right? You, by a teletype or so, you talk to a human, and you talk on a different channel. You talk to a machine, and you try to find out by an intelligent conversation or whatever means whether your conversational partners are conscious or self-aware, yes, or so on. And if you can single out the machine with higher chance than 50% that it appears to be not conscious, then maybe it isn't. But if you can't distinguish it from your interaction, then this is, I think, a very good test for that the machine is conscious. There are also other means we could do. For instance, for humans, we could - and these experiments are done - measure the brain activity, and then get self-reports from the test subject what they feel and whether they feel conscious and what they have thought and so on. And that's called the neural correlate of consciousness to relate conscious experience to activity patterns in neurons. So then you get a theory about which patterns in neurons create consciousness, and maybe this theory can be transferred also to robots if they are built in a similar way, say the neural network approach.

[00:24:13] Art Bell:  
All right, professor, hold tight. We are at a-

[00:24:14] Marcus Hutter:  
That's sometimes called the easy problem of consciousness.

[00:24:17] Art Bell:  
Yes, it's not an easy problem. We are at a break point, professor.

[00:24:20] Marcus Hutter:  
I'm sorry.

[00:24:21] Art Bell:  
We've got a break here, so hold tight. This is Midnight in the Desert. Professor Hutter is my guest from Australia, and we'll be right back.

[00:24:23] Leo Ashcraft:  
Dark Matter News. I'm Leo Ashcraft. Has Atlantis been discovered in the Bermuda Triangle? Scientists working off the coast of Cuba have verified via sonar that there are ancient ruins at the bottom of the ocean, about a mile in depth. Four large pyramids and other city-like structures have been detected, which may have a connection with the legend of Atlantis. Commonly known as the Cuban Subsea Complex, this discovery may lend support to the theory and speculations that Atlantis suffered from rising waters and eventually had its demise when the land sank into the Atlantic Ocean. A couple working with the Cuban government first reported on the discovery in 2001 and has since returned to the site for further investigation. Some symbols found on the structures were also found elsewhere in Cuba. It was estimated that it would have taken around 50,000 years for the structures to have sunk to its current depth. Large stone blocks and formations are clearly visible from the data, and a marine geologist stated that there are no known cultures at that time which had architectural capability to create such complicated formations.

So, what will happen if SETI actually makes contact? Will we even understand the language that is sent back in the message? The branch of SETI called communication with extraterrestrial intelligence focuses on deciphering messages from space, whether it be a direct unencoded contact attempt or if the message is encrypted and needs to be decoded. After confirming a signal, the task of extracting information from it could prove to be an extensive process, depending on the nature of the received message. Many SETI researchers expect the signal to be a direct and deliberate contact, taking the form of an ambiguous nature. Andrew Siemion, a PhD candidate in astronomy at SETI Berkeley, says that due to the random motions of the particles that are ultimately at the source of natural electromagnetic emission, these emissions tend to get spread out in frequency or in time. Technology, on the other hand, is capable of producing very fine time and frequency structure. We can use this fine structure to distinguish between natural and unnatural sources. It is thought by scientists and mathematicians that forming a signal which denotes intelligence shouldn't be too difficult to create for our potential cosmic neighbors, and they expect the message to be in the form of a mathematical code, and don't expect the signal that simply translates to "Lucy, I'm home."

The Atlantic Paranormal Society, otherwise known as TAPS, recently investigated the Wild Turkey Distillery in Anderson County, Kentucky. Some employees claim that the founding family member's ghost may be lurking about the plant. A human-like figure was discovered in a recent photo and has sparked curiosity. Wild Turkey employee Courtney Clare told investigators, "You would hear weird things get shifted. Sometimes we would hear laughter. The building was always kind of creepy, anyways." Other employees claim that the noises may be caused by the ghost of two men who died at the distillery some years ago. The group plans to make a few stops in Kentucky for the tenth season of Ghost Hunters. The episode titled "Barrels of Boos" aired this week on the Syfy Channel.

NASA has confirmed that the Earth will experience 15 days of total darkness between November 15th and November 29th, 2015. The event, according to NASA, hasn't occurred in over 1 million years. So says the website Newswatch33. While the article seems legit and the NASA official cited in the article, Charles Bolden does work for NASA. According to Snopes, the website Newswatch33 is not a legitimate news outlet. Snopes says that Newswatch33 hoaxed social media users a number of times since its inception, falsely claiming supporters raised $4 million for the defense of Charleston shooting suspect Dylann Roof, that a girl was electrocuted by her iPhone earbuds, that Jay Z and Beyoncé purchased the rights to the Confederate flag, and that the government had impregnated inexpensive cigars with listening devices. The moral of the story: Be careful what you read while surfing the internet.

[00:28:25] Art Bell:  
All right, well, quite a bit of recognition already, Professor. I've got a message on the computer that says, "Wow, Marcus Hutter, the AIXI guy. This is an excellent guest." And so there you have it. As soon as you explain what AIXI is,

[00:28:42] Marcus Hutter:  
Okay. So that's my baby, my theory, which I developed 15 years ago, and I'm still developing it. So I've mentioned already that there's lots of progress in specific problems which require intelligence, but the big goal is to develop general systems. One obstacle is that we don't really know what intelligence is, and after a couple of detours in my life, so about 1998, I had the key insight. Some of it already was done by Solomonoff in the 1960s, which I rediscovered and then found later. Is that compression, data compression, is closely related to being able to predict well, which is a key ingredient to then making good decisions and then to act well, which you want for an intelligent agent.

[00:29:49] Art Bell:  
Define what you mean by data, if you would, by data compression.

[00:29:53] Marcus Hutter:  
Ah, so in general, by data, I mean let's assume you have a file stored on your computer, and you want to save space. What you do is you compress it. You put it in a ZIP file.

[00:30:04] Art Bell:  
Yes.

[00:30:04] Marcus Hutter:  
And so that's what I mean with data and data compression.

[00:30:09] Art Bell:  
Okay.

[00:30:09] Marcus Hutter:  
More generally, it is any kind of information which you can store digitally and then you compress it. And if you now compare that, what scientists do, we have data and we look for patterns. So what does it mean for looking for a pattern? So assume I see a sequence which is one zero one zero one zero one zero.

[00:30:29] Art Bell:  
Right.

[00:30:30] Marcus Hutter:  
So this looks like a pattern. Okay, one zero repeated. So we have now a theory how the sequence is generated. Not how the sequence, but what the sequence is, namely repeatedly one zero. And if you want to do a prediction, we may well predict maybe the next two bits are again one zero and then one zero again. So what we have effectively done, we constructed a simpler description of our data. Just rather than just raw storing it, we said print one zero and repeat for a couple of times. And so that was a very simple example, of course. But that's also how IQ sequences work. So you see an IQ test: one, two, three, four, five. What comes next? Right?

[00:31:13] Art Bell:  
Right.

[00:31:14] Marcus Hutter:  
It seems to be you know a number and then you add one, you add one, you add one. You can write a little program which does that. And if you then run the program, it will predict one, two, three, four, five, and then six comes next. And so this principle generalizes. Whatever data you see. It could be weather data or stock market data. You look for a simple explanation, which means a simple description of your data, and then you can use that for making predictions, which is a key component for intelligent behavior. So that is one as- so that's the one aspect, and then so there's one-half of the AIXI model, and the other half then does the following. Now we have a theory how to predict the future. Of course, not perfectly, right? We can make mistakes, and then you need a mechanism for using this for making decisions, and that's called sequential decision theory. That has been developed a long time ago. It's a solid theory which is out there. And what I've just done is combined the sequential decision theory with this universal scheme of making predictions. And the theory I coined AIXI, and this is a mathematical theory which you can then theoretically analyze. And what you can prove, in a certain sense, that this is the most intelligent agent possible.

[00:32:41] Art Bell:  
Huh. All right, let's take the stock market as an example of something that you might want to predict. You can certainly predict trends. You can record, compress history, and look at it over long periods of time, and I suppose be somewhat successful. But then there are so many variables that begin to come along, like the bubbles that we create around the world, whether it's in China or the U.S. Our housing bubble here, and I guess theirs there. And then, of course, you've got the even more complex aspect of human emotion tied up, and so it gets very complex, does it not? Trying to predict.

[00:33:30] Marcus Hutter:  
Yes, it is a very complicated problem to predict the future. Indeed, if you could do it well, we could all become rich, right? But and the theorems and the algorithm doesn't say it will be an excellent predictor in all circumstances, but what you can show is: let's assume you have some data, weather data, stock market data, and there is some unknown algorithm which could do reasonably well or to a certain degree on this data. Then this meta algorithm, which is called Solomonoff induction, will do as well. And we already know Solomonoff induction. So what that means is you can have data from any source, and Solomonoff induction will work as well as any other conceivable algorithm. If there is, of course, no way to predict the future, if you have random noise or maybe you have really the efficient market hypothesis and nobody can predict the future, then Solomonoff induction will fail too. The statement is that if something works well, Solomonoff induction works at least as well. So we can always use this, and nothing else can work better.

[00:34:44] Art Bell:  
Now, right? There's two things that I don't understand. You've got to understand you're talking to a layman here. I understand the concept of data compression, for example, but I do not understand why data compression makes prediction and or even intelligence more possible than otherwise. It saves space, yes, but what does it do? And I understand that you've got a competition about this, and we'll talk about that. But I've got to understand it first. What is it about compression that gets us going faster toward intelligence or prediction?

[00:35:27] Marcus Hutter:  
It's not going faster there, but it's a necessity. So there's something called a very old principle which is called Occam's Razor principle. And Albert Einstein also paraphrased it and said we should do everything as simple as possible, but no simpler. So many scientists have paraphrased this principle, and what it says is the following: So if we have data and we want to understand it, we come up with theories, and these theories should be as simple as possible, not to save space or to make it easier to understand for us, but simpler theories are better theories, are better for prediction. More precisely, if I have two theories which describe my existing data equally well, the simpler theory is the more likely one to make good predictions for the future. I have given you already two examples. One is say IQ sequences like one, two, three, four, five. I could give you a crazy model, right, which predicts that the next number is seventeen. One, two, three, four, five, seventeen. Right, but nobody would predict that in an IQ sequence, and normally seven doesn't happen. Seventeen doesn't come up. Six is the next number because it's much simpler. You just add one to the number. It's a very simple explanation. To give you maybe a more real-world example, so in the old times where we had the geometric, sorry, geocentric world model or model of our solar system, the sun rotated around Earth and the other planets. And initially, it was fine, but then with more precise observations, one realized, oh, these are not really circles; these are distorted circles. And then we have the epicycles, and the model became more and more complicated.

[00:37:21] Art Bell:  
Right.

[00:37:22] Marcus Hutter:  
And then we came up with the heliocentric model. Oh, if you put the sun in the middle, and we allow for ellipses, then everything is easy. All planets are just ellipses around the sun. It's a much easier explanation of our observations compared to the geocentric model. And indeed, this simpler model also then makes much better predictions, like you could predict, you know, the further planets out there based on distortions of the ellipses.

[00:37:52] Art Bell:  
Okay, I'm still not understanding the aspect of compression, and-

[00:37:58] Marcus Hutter:  
Um, ok-

[00:37:58] Art Bell:  
Maybe you just explained it to me and it went right past me.

[00:38:02] Marcus Hutter:  
Okay.

[00:38:02] Art Bell:  
I understand.

[00:38:03] Marcus Hutter:  
I give you- I do it one- try once more.

[00:38:05] Art Bell:  
Okay.

[00:38:05] Marcus Hutter:  
So you see, and I, and sorry, I have to give a very simple example, otherwise it will take hours. So I give you the sequence, or your data is one, two, three, four, five, six, seven, eight, nine, ten, eleven. Say up to one thousand.

[00:38:20] Art Bell:  
Okay.

[00:38:20] Marcus Hutter:  
Okay. So this is the data on a piece of paper.

[00:38:23] Art Bell:  
Okay.

[00:38:24] Marcus Hutter:  
And now you want you know it. I don't know it. And now you try to tell me what is on your piece of paper. You could either fax me the whole piece of paper, and I get the number sequence, or you could do something else. So what could you do to tell me what is on your piece of paper?

[00:38:41] Art Bell:  
I guess I could. Well, let me think. What could I do? I could. I'm trying to think of how I can compress it. So.

[00:38:49] Marcus Hutter:  
Yeah.

[00:38:50] Art Bell:  
Perhaps impress you. I guess I could. I could put it in an. I don't know, Professor. I could.

[00:39:01] Marcus Hutter:  
So I tell you. So what you do is, you write a very small program, which says print the number one, then add one to the number.

[00:39:10] Art Bell:  
Yes.

[00:39:10] Marcus Hutter:  
And then print this number, and then you repeat it 1,000 times. So you print a one, add one, that gives two, print this number, add. So you have a very short program, which prints one, two, three, four, five, six. Every child can sort of write this program and print the first thousand numbers.

[00:39:25] Art Bell:  
Okay.

[00:39:25] Marcus Hutter:  
And that is what I mean with compression. You have now a very short description, what is on your piece of paper. So there's very little information content in the sequence one, two, three, four, five, up to one thousand, because it can be highly compressed. It's just all numbers between one and thousand. So I gave you a very short sentence. You think about linguistic description of your data, and this description, if this is shorter than the original description, so count the number of symbols, right?

[00:39:55] Art Bell:  
Right.

[00:39:56] Marcus Hutter:  
Yeah.

[00:39:56] Art Bell:  
Okay.

[00:39:56] Marcus Hutter:  
Then this is called compressed.

[00:39:59] Art Bell:  
Okay. All right. Actually, I do get it now. Finally, you have associated a contest of sorts with this, and I assume that you're looking for a better way to compress, a shorter way, a simpler way, until you finally get to the ultimate simplicity to achieve something, right?

[00:40:21] Marcus Hutter:  
Yeah, exactly. And the motivation is, and I explained it on this website in detail. The website is `prize.hutter1.net`. More or less what I've just explained in the last couple of minutes, but with much more detail and much more examples. And here I don't take these simple number sequences or stock market data, but the goal of AI is to build human-level intelligent systems. And we humans have a lot of knowledge, so what I took is I took one gigabyte of Wikipedia, and don't take it too literally, but you can estimate the symbolic knowledge, so not the visual knowledge, but the symbolic knowledge in an adult human brain, which is about one gigabyte. So I just took a chunk, one gigabyte of Wikipedia, because it contains a lot of human knowledge as a very crude proxy for what is in a human brain.

[00:41:19] Art Bell:  
Yes.

[00:41:20] Marcus Hutter:  
And now, if you sort of understand or believe the relation between compression and prediction and intelligence, this means that the better we are able to compress this one gigabyte, the more we have understood how to build intelligent systems. And the contest is about beating the existing data compressors.

[00:41:43] Art Bell:  
What would win the prize?

[00:41:46] Marcus Hutter:  
Ah, so if you beat the existing record at the moment we are at 16 MB, if you beat the existing record by 1%, you get 1% of the prize (which is €50,000). If you beat it by 10%, so your compressed file size is 10% shorter, you get 10% of the €50,000, and so on.

[00:42:08] Art Bell:  
Wow! And I take it nobody has yet collected.

[00:42:12] Marcus Hutter:  
No, that's not true.

[00:42:14] Art Bell:  
Oh.

[00:42:14] Marcus Hutter:  
So there have been several entrant- entries, and there was one Russian guy who won three times in a row over a couple of years. Each time, 3% of the prize, and so there was progress. So about 10% or so, we could improve over the state of the art until since we started the contest in 2006, and now it has stalled a little bit. It seems to be very hard to beat this Russian guy.

[00:42:47] Art Bell:  
All right. You mentioned earlier a little Japanese model that people actually became emotionally attached to. When you get the opportunity, there is a British television series called Humans about very, very, very human-like artificially intelligent beings. And I need not give you the plot, but it is very interesting. And they are striving to get a little bit of code that will tip them over the edge to become sentient, to become self-aware.

[00:43:23] Marcus Hutter:  
Okay.

[00:43:23] Art Bell:  
And at any rate, what happens is these AI robots are in people's homes as helpers, just as we always imagined it might be - doing the dishes, bringing you a drink, letting you sit on the couch, I guess, and rot away, doing everything for you. But the people became extremely attached to their AI companions to the degree that at some point, now this is just television, of course, but at some point, some of them disregarded their partners otherwise for their AI companion. If you look far into the future and imagine something like this, can you imagine that occurring?

[00:44:13] Marcus Hutter:  
Easily, I mean, there are already now people who are more attached to their dog than to their partner.

[00:44:20] Art Bell:  
Yes, yes.

[00:44:20] Marcus Hutter:  
You don't need an AI for that.

[00:44:22] Art Bell:  
No, it's true. It's true. So apparently, there's a little bit of danger there, even if they're nothing but, I guess, super intelligent is the way I would put it. It will be enough, so this attachment will occur, and I wonder if that is a healthy and a good or a very bad thing.

[00:44:43] Marcus Hutter:  
I think that's not for me to decide. I mean, that really depends on society and how the society changes and what they value, and it is often that things which are very different from how it is now? We feel that this is not good, but once it's there, you know, we like it.

[00:45:06] Art Bell:  
Yes.

[00:45:07] Marcus Hutter:  
So, it's really hard to tell. I mean, to give you an analogy, you know, privacy was once held quite high.

[00:45:16] Art Bell:  
Yes.

[00:45:17] Marcus Hutter:  
Nowadays, young people are absolutely ready and easy to give up any aspect of privacy.

[00:45:24] Art Bell:  
Right.

[00:45:24] Marcus Hutter:  
I mean, wherever they are, it is logged because once you have a mobile phone, your position is logged, and you should expect that all this data at some point becomes public. I mean, if Julian Assange is able to get into military computers and put it on WikiLeaks, right? All this other data will eventually also become public. So where you have been in your life in the last 10 years will become public. In London, there are more surveillance cameras than there are people, and everything is recorded. And actually, sort of with AI technique, then it is also possible to use this data in an efficient way. So, and I mean, I really don't like this surveillance, but most young people have no problem with it; they accept it easily. And going back to your example with having artificial partners rather than real partners, it could easily be that we get used to it, and most people prefer it, right? Like some people nowadays prefer their dog.

[00:46:22] Art Bell:  
I suppose so. Let me ask this: science doesn't really consider the moral ethical consequences necessarily of what it does. In other words, if we can create something close to a sentient being that people would become that attached to, people in your business probably wouldn't think very hard about the ethical consequences of it because you can do it. Is that unfair?

[00:46:58] Marcus Hutter:  
It's not our majority business, but it's not true that we don't think about it. I mean, those people who work on AGI or care about AGI are usually quite knowledgeable about this. I mean, not everybody can write and be very active in this area, but at least I consider that too. I mean, I have written maybe one or two papers in this area, so we are aware of that. But your example isn't the worst case, right? I mean, there are some things which seem to be objectively good or bad. Say, eradicating all sentient life on Earth seems to be an objectively bad thing. Yeah, so we should be definitely concerned about that.

[00:47:40] Art Bell:  
You know what? Eradicating all life on Earth is an absolutely perfect place to break, and that's what we're going to do right now, is break. Professor, There are many people who feel that if a machine, an artificially intelligent machine, were to contemplate, you know, the situation of man. Actually, this goes to a movie. Though it's always easier for people to relate to movies. Transcendence is a perhaps one example that any machine would look at and predict the consequences of what man is now doing on Earth, and perhaps decide to eradicate us, which frankly might not be a completely irrational decision, and that's of some concern to people. What do you think?

[00:48:39] Marcus Hutter:  
Yes, definitely, this is a possibility, but there are also more benign outcomes. I mean, just because the majority of science fiction end up with humans being eradicated or marginalized, doesn't mean that this is also the most likely outcome in reality. But it's a definite possibility which we have to consider carefully. But there also it's also possible to have good outcomes naturally. So, for instance, to give you one analogy, I mean, we humans dominate the planet Earth in a certain sense, yeah. But on the other hand, there are lots of insects, like say ants, around, and as long as these ants don't go into our house, yeah, or on the countryside, we don't mind they exist. We just coexist. We don't go out and eradicate them because mostly we don't care about these ants. And this might be a possibility with super intelligences, right? They develop completely different goals and habits, and they don't care about us whether we exist or not. And it could well be that we just coexist. Maybe they go into space. They don't care about living on Earth anymore, or something. Of course, we should not sort of just blindly hope that this outcome will be realized. So we should be aware of the diverse outcomes.

[00:50:13] Art Bell:  
You are aware of the laws of robotics, right?

[00:50:17] Marcus Hutter:  
Yeah, yeah, sure.

[00:50:18] Art Bell:  
Okay, so can we take something like the raw laws of robotics and apply them to AI, or once you achieve AI and sentience, you might not be able to dictate anything at all in the long term? How do you feel about that?

[00:50:41] Marcus Hutter:  
So I mean, as you know, with the Asimov's law of robotics, I mean, most of his short stories are centered around these laws, and then although the robot literally respects these laws, things still break down, and that is indeed a real problem. And there is research going on this direction, actually, also, for instance, Google DeepMind. I mean, so they're well aware of this problem, so they have a safety team considering future of AI safety, and they're considering these questions: How could we build provably benign or friendly AI? I'm personally not too convinced that this approach will succeed, but it is definitely approach which should be considered because you know maybe it will work, yeah? Another approach is this reinforcement learning approach which you mentioned at the beginning where you raise your intelligent robots. I mean, like a baby, it's blank slate at the beginning, and then it interacts with humans. It gets a reward signal, a positive one for good behavior. You punish it like the carrot and the stick for bad behavior, and then with some luck-and again, it's hard to prove that this will work out-but there is a chance because the system grew up in a human environment that it then will value human life and will not, you know, as soon as it has surpassed human intelligence, will suddenly decide to kill us all. Well, there is. I mean, it's like with children, right? You raise your child, and it usually, you know, your children don't suddenly kill you in order to inherit all your money, even if they could get away with it.

[00:52:32] Art Bell:  
Not generally.

[00:52:33] Marcus Hutter:  
Because they have some, develop some attachments to the parents.

[00:52:36] Art Bell:  
Hopefully, yes. Well, you mentioned a dog, and you know, positive reinforcement and negative reaction in order to slowly teach. But you know, every now and then, you still get a bite.

[00:52:55] Marcus Hutter:  
That's- yeah.

[00:52:56] Art Bell:  
You know, you still get bitten is what I'm saying. And so, while you might attempt to guide with positive reinforcement, AI in a certain direction might even seem that you're succeeding. There could easily come a point at which it would decide to bite.

[00:53:16] Marcus Hutter:  
Yeah, that that can well be, yeah, and we have to be aware of that and try to avoid that. As, like, with nuclear energy, right? We can use it for good, yeah, or we can use it to destroy ourselves. But AI also, actually, I mean, has also the chance of lowering the risk of our extinction. So, of course, AI, if it's there, they could decide to destroy humanity. But on the other hand, AI is able to make better decisions and try to avoid other wrong decisions we might make. So, in sum, it is not clear whether, in the long run, actually, AI helps us to lower the risk of self-extinction or increases it. So, for instance, we could use AI for better governance, right? Yeah. So, I mean, if I think about if I have a benign AI making completely rational political decisions, yeah, compared to irrational politicians who are often interest have self-interest just to stay in power, I'm not sure what type of government I prefer. I mean, things can go wrong with humans governing countries as well, not only with computers.

[00:54:37] Art Bell:  
Oh well.

[00:54:37] Marcus Hutter:  
There's actually a very- I think the most realistic movie of computers taking over.

[00:54:44] Art Bell:  
Yes.

[00:54:45] Marcus Hutter:  
Is actually from the 1970s, so already 45 years old. It's called Colossus, the Forbin Project.

[00:54:52] Art Bell:  
One of my favorites, actually.

[00:54:54] Marcus Hutter:  
Which is really worth to look at. I mean, of course, there's little action, but that makes it even more realistic.

[00:54:58] Art Bell:  
Oh no, I love the movie.

[00:55:00] Marcus Hutter:  
Ah, you know it. Okay.

[00:55:00] Art Bell:  
Oh sure.

[00:55:01] Marcus Hutter:  
Great, yeah.

[00:55:01] Art Bell:  
Yeah.

[00:55:01] Marcus Hutter:  
So I think that's still the most realistic movie. Sorry for that.

[00:55:07] Art Bell:  
That was interesting.

[00:55:08] Marcus Hutter:  
For AI taking over, and in the end, I mean, that was a good outcome. Yes, we lost sort of some power, but the system was benign to humans and governed it in a way which was, in the long run, probably much better for humans than if humans stayed sort of in control. I mean, at least in this movie.

[00:55:29] Art Bell:  
Would you now be comfortable with whatever level of AI we now have, with putting the best AI we have in charge of our national defense?

[00:55:44] Marcus Hutter:  
Now, currently, not. I mean, the AI systems are way too limited to make intelligent decisions. I think-

[00:55:49] Art Bell:  
Well, on something like global thermonuclear warfare.

[00:55:56] Marcus Hutter:  
I mean, the only smart decision is not to start a thermonuclear war, right?

[00:56:05] Art Bell:  
Well, yeah, of course, that's right.

[00:56:06] Marcus Hutter:  
The algorithm is super simple, right? Don't press the button, yeah.

[00:56:10] Art Bell:  
Yes, yeah, indeed, but we do have early warning radars. We have various technological capability that could be fed into a machine that would look at that and decide if, in fact, we were truly under attack or we were simply responding to some piece of space junk re-entering, or even some benign launch somewhere, or series of launches that could be misinterpreted by a human, but might just be looked at and discarded right away by a good machine.

[00:56:50] Marcus Hutter:  
Yeah, look, you have to look at these systems and how well they work. I mean, if a human makes a decision based on some visual image and he can make an error, or they let a computer do it. It can make an error, and by you know sufficient experiments, it is determined that the computer is more reliable, right? Then it makes sense to put the computer in charge. I mean, the best thing probably would be that still a human is in the loop and can override the decision or makes the final judgment. Although I would then expect that people more and more rely on the judgment of the computer because they give you the example of car driving, right? I talked about that before.

[00:57:35] Art Bell:  
Sure.

[00:57:35] Marcus Hutter:  
You have 30,000 deaths per year. Autonomous car driving, maybe we reduce it to 10,000 just to pick out some number, right? And if that's the case, although now we have sort of machines killing 10,000 people per year, it's the rational thing to do. It's still better than humans killing 30,000 people per year in car accidents, right?

[00:57:56] Art Bell:  
Sure, sure. Well, all right.

[00:58:02] Marcus Hutter:  
Of course, we always have to consider the long-term danger, right? I mean, sort of like with nuclear power plants, right? You know, although you know they have the highest safety standards, some things can go wrong, and you have to plan for this worst case scenario, like we do for humans, right? I mean, you can have a president who suddenly becomes insane, right, and tries to press the button. That's the reason why multiple people have to, I think, as far as I know, have to agree to that. So we need, of course, extreme safety measures for extremely dangerous things, like we need when humans are in control.

[00:58:39] Art Bell:  
Do we have machines that are capable of making decisions at those kinds of levels yet? I think not. Right? Or we, we, we wouldn't-

[00:58:54] Marcus Hutter:  
No, I think not the bigger strategic and even tactical decisions. So it's more on a very low scale. You know, interpreting images, whether this is a missile or you know just a fly or something, and then classifying it. I think there the systems are, or there can be many systems which already are superior to humans on this very low level, but not on the higher level. To give you another example, if we want to go away from the military, so one of the early successes in AI were expert systems, and interestingly, the areas of most success were medicine and law. I'm joking because these are rather simple areas, right? You have a lot of knowledge, but the inference you do is in a sense rather simple. So if this and this precondition holds, then you have this disease, or then you can conclude this and this in the law. And so I can could imagine, you know, that maybe the next job which is lost to computers is lawyers, because I mean you need a lot of knowledge, which is easy for computers, and then following the rules is sort of also easy. And then picking the right ones, or the ones which favor your outcome, is maybe also not so hard. And then you have the lawyer, and they have their opposing lawyer, and that can be maybe automated. The judge, in judging then all this information, that is probably the last thing which can be automated.

[01:00:23] Art Bell:  
Well, would you imagine an attorney, an automated attorney that is making a case, and of course is has available to it all the case law in the world?

[01:00:38] Marcus Hutter:  
I could easily imagine that, and to be superior than any human lawyer,

[01:00:44] Art Bell:  
But not the judge.

[01:00:46] Marcus Hutter:  
Not the judge. Not for a long, much longer time.

[01:00:49] Art Bell:  
But many, many times, Professor, cases are won or lost. I'll say won in this case, on emotional pleas made to juries that the silicon lawyer you're describing wouldn't be able to make.

[01:01:08] Marcus Hutter:  
I'm not so sure whether it could not make it.

[01:01:11] Art Bell:  
Really?

[01:01:15] Marcus Hutter:  
I mean-

[01:01:16] Art Bell:  
He had a very difficult childhood. He was whipped by his dad when he was five years old. So it's no wonder he did what he did, right?

[01:01:28] Marcus Hutter:  
Yeah, but this is. I think the relation between certain behaviors and certain histories, and emotional, say, significance or strength, could be learned by a machine learning system and then exploited. Once you tell the system, you know that a jury is much more sensitive to the emotional part than to the factual part, or so. I don't claim, you know, like with lawyers. I mean, most lawyers, you know, are not really emotionally involved in the case; they just present it in a way. It's like robots, right, presenting an emotional case to get the jury on their side.

[01:02:10] Art Bell:  
Yes.

[01:02:11] Marcus Hutter:  
Yes.

[01:02:12] Art Bell:  
Exactly. All right. Hold tight. If the glove doesn't fit, you must acquit. I don't know. Maybe we'll be right back.

[01:02:25] Art Bell:  
And, Professor, I get messages as I do the program. Here is one for you from Tammy in Texas, who says, "Art, would you please ask Dr. Hutter what he thinks about Stephen Hawking's prediction that AI will be the end of humankind? How would this occur?" Thank you.

[01:02:47] Marcus Hutter:  
It could be, as I said before, but it depends on how we approach it, which is maybe only partly in our control, but maybe we have some control over it. So to give you some scenarios, how the future could look like. So we could, you know, develop AI artificially. We have suddenly the super intelligent systems which are so smart they feel that humans are dangerous. They kill us all, like Terminator-like scenario. Okay, so that's one scenario. Another scenario is that we enhance ourselves. So for instance, maybe we already enhance ourselves. We have all smartphones. We can look up all the knowledge in the world in seconds. We don't do simple calculations anymore. That's all in our smartphone. So next step is, and experimentally it's already possible that they implant chips in our brain, and rather than viewing at the result and speaking or typing, we just think about the question and the questions get answered. Okay, and if you do that early on, if you implant it early on your life, it will become extremely natural.

[01:03:57] Art Bell:  
Yeah.

[01:03:57] Marcus Hutter:  
It's like with an exoskeleton. So if you have ever used an exoskeleton, after a while it feels like this is your own body.

[01:04:04] Art Bell:  
Mm-hmm.

[01:04:04] Marcus Hutter:  
Okay. Especially if it has sensors, so you will have the feeling that this external knowledge and the external processing capacity and maybe decision making capacity, which you then have in your artificial part of the brain, that feels like you. And the computers get better, the algorithms get better, and more and more of knowledge and decision-making you will delegate to your artificial brain, and it will come very natural, right? Like looking up in a book, and you know we slowly evolve in this direction. We can become all cyborgs, and you know eventually, and as long as it's sort of slowly, you know, people adapt and get used to it, it feel natural. And you know, maybe there is there a point in time when you realize, oh my god, I haven't used my own biological brain in the last two years. I delegated everything to my artificial part. Maybe I can switch that off. Yeah, this biological piece - it's not really necessary anymore.

[01:05:06] Art Bell:  
It atrophied anyway.

[01:05:09] Marcus Hutter:  
So have we now eliminated or destroyed humanity, or not, or have we just evolved to a higher intelligence

[01:05:19] Art Bell:  
Ah, yes.

[01:05:20] Marcus Hutter:  
in this scenario?

[01:05:21] Art Bell:  
Okay. Well, what specifically do you think Hawking is concerned about?

[01:05:28] Marcus Hutter:  
Look, Hawking is not an expert in artificial intelligence, and that's often the problem if people who are very famous in one field start to talk about a different field. So, I think he doesn't have any more credibility in having fear than many others. And there is a valid risk, and we have to be careful, like with all technological developments. But there is also a chance, and this depends on society, on political structures, and so on, that we can get it right.

[01:06:05] Art Bell:  
All right, now let me try this one out on you. Again, I'm gonna have-

[01:06:09] Marcus Hutter:  
So sorry. Before you can continue, can I add one more thing?

[01:06:13] Art Bell:  
Sure.

[01:06:13] Marcus Hutter:  
I don't think the solution is to stop AI research because if you do it, then others, say Chinese or other countries,

[01:06:22] Art Bell:  
Oh, absolutely.

[01:06:23] Marcus Hutter:  
Will continue to- or it will go underground.

[01:06:25] Art Bell:  
Absolutely.

[01:06:25] Marcus Hutter:  
Which is more dangerous. So maybe one could slow it down, make more control mechanisms, and eventually we will have ethics committees looking over AI research and checking, you know, the danger in these things.

[01:06:42] Art Bell:  
That'd be wonderful.

[01:06:43] Marcus Hutter:  
But it will come eventually, right? You cannot prevent it.

[01:06:43] Art Bell:  
And also- yeah, but we will also have black budget stuff going on behind the scenes that nobody knows anything about because we always do. Now, I guess I want to ask a little bit about the possibility of a human mind or a machine, I guess, getting to the point where a human mind could be uploaded or downloaded, however you want to think about it, into a very large or very compressed for you, professor, data center and the brain itself successfully transferred.

[01:07:31] Marcus Hutter:  
Yeah, that's the movie Transcendence was about that.

[01:07:35] Art Bell:  
It was,

[01:07:36] Marcus Hutter:  
And to a large degree, it was nicely made. Yeah, and that's another possibility which I have not mentioned yet. Right, so you have a sufficiently powerful computer, and in a sense, that's the most easy solution to the AI problem. The only thing we need to have is sufficiently fine-grained brain scanners, and then simulate the human brain in the computer. And I strongly believe-I'm not a philosopher, but I can give you some halfway convincing arguments why I believe that. I think consciousness will transfer, identity will transfer, all those things, like in the movie Transcendence, and then you can have a virtual life in a virtual environment, and then at some point the movie breaks down, and you know when you when these robots come and-

[01:08:20] Art Bell:  
Oh yes, yes, of course, yes.

[01:08:21] Marcus Hutter:  
Brain gets implanted into robots, and then you have these fights just to have some action in the movie.

[01:08:23] Art Bell:  
Yes but you said consciousness will transfer. You believe?

[01:08:29] Marcus Hutter:  
Yes.

[01:08:31] Art Bell:  
Whoo. So you believe then that consciousness is a end product of x amount of processing and storage.

[01:08:43] Marcus Hutter:  
Yes, I think consciousness. I mean, I cannot prove that. Right, nobody can do that. That consciousness is just an emergent phenomenon. Certain structures and certain information processing will lead to the emergent phenomenon of consciousness, like we have, you know, emergent phenomenon of turbulences or fractals or all kinds of other things. I cannot prove that. There are some arguments, you know, like the neuron replacement argument. You replace one of your neurons by an artificial neuron which has the same functionality. Do you think you will lose your consciousness? Probably not, right? And then you replace another one, another one, another one, and either you gradually reduce consciousness, then your behavior would change, right? If you're unconscious, you behave differently, yeah. Or it's suddenly you will lose your consciousness. But then the question is, at which neuron you will lose your consciousness? So there are some philosophical arguments why consciousness will be transferred.

[01:09:49] Art Bell:  
If you were able to transfer the entirety of a human brain into a machine, would it be different in that, for example, it would not require a sleep, or would consciousness, by its very nature, require a rest period? Do you think?

[01:10:14] Marcus Hutter:  
Now, if you transfer a human brain in the computer and simulate it one to one, yes, it will also require sleep. There's some reason why the human brain requires sleep. I mean, there are various theories for that, for you know, processing the information and which has been acquired during the daytime and stored appropriately in other theories.

[01:10:33] Art Bell:  
Yes.

[01:10:34] Marcus Hutter:  
So this will stay, but I don't think that consciousness is necessarily related to a sleep pattern. I mean, this has been-

[01:10:42] Art Bell:  
No, no. I wasn't trying. I'm sorry. I was not really trying to relate. Just ask if sleep would still be required, and you're saying yes, which is very interesting because all of that data is now in a machine that can run, assuming it's powered up properly, 24 hours a day. But you think there would be apparently some sort of deterioration without sleep?

[01:11:08] Marcus Hutter:  
Yeah. Look, the brain does something during our sleep. It's not switched off, right? And-

[01:11:14] Art Bell:  
Yes.

[01:11:16] Marcus Hutter:  
So it processes the information stored in the brain and does something with it. We don't know exactly what, and it seems that this period is necessary to stay sane. Okay, what does it mean to stay sane? That means that the pattern, the future neural firing pattern in your brain, is such that you can function well. And if you just transfer the brain to the computer, nothing will change that, right? The patterns still work in exactly the same way. It's just simulated. So you need, if you want to simulate sleep.

[01:11:50] Art Bell:  
Oh, that's absolutely fascinating. All right, professor, hold tight. We are at a breakpoint. So the brain in a machine would have to sleep as a human does, even though it's all silicon or whatever it is that we finally make a or store a human brain in.

[01:12:08] Leo Ashcraft:  
Dark Matter News. I'm Leo Ashcraft. Watch out, Virgin Galactic. There's a new space tourism company in town. A company called World View is planning to float passengers up to the edge of space, about 20 miles into the sky via balloon by the end of 2016. While there's no real consensus on where exactly space begins, the International Astronautical Federation thinks it starts at the 100-kilometer mark, about 62 miles up. And according to that definition, this five-hour joyride gets you a third of the way there. It also includes cocktails, stunning views of the stars and the blackness of space, the curvature of the Earth, and all for the hefty sum of only $75,000. That's about the price of a new entry-level Tesla. While World View has not tested the balloon with passengers, Popular Science has reported that this last test included a computer system and a high-definition video link from Montana State University and a technology that measures ozone gas at the University of North Florida. The data gathered will help inform future development of the balloon. Take a look at the photos of the balloon and this Winnebago-sized space capsule, which contains a bathroom and a refreshment bar, at `darkmatternews.com`. Got news tips? Send them to us at `darkmatternews.com`.

The Library of Congress holds many images of a missile site, radar building in North Dakota in the shape of an uncapped pyramid. The Safeguard Program was created in the 1960s in order to shoot down Russian missiles. And these images taken by a government employee shows the pyramid, which was built in order to track the end of the world via radar. The pyramid features what appears to be an all-seeing eye on each of its sides, and some have compared it to the Mayan ruins at Chichen Itza. Both were monuments built for the purpose of navigational tracking and may have had a somewhat similar yet still chilling apocalyptic, anticipating purpose. And we've got these photos up for you now at `darkmatternews.com`. Let us know what you think of them. Take a look at them. Let us know what you think.

Forget constantly stopping to refill your water bottle on long bike rides. This designer has come up with a new way to quench your thirst on the go. Kristof Retezár, a student at the University of Applied Arts in Vienna, Australia, has invented a little thing called Fontus, which he calls a self-filling water bottle for your bicycle. According to Retezár, this device collects the moisture contained in the air, condenses it, and stores it as safe drinking water. It's powered by solar energy and can yield up to a half a liter of water per hour if you're riding in the right amount of sunlight. He says he was motivated by the idea of bringing clean drinking water to those who have little or no access to it and must rely on bicycles as their primary source of transportation. The revolutionary idea is in the running for a James Dyson Award.

There's an interesting and well eerie photo up at `darkmatternews.com` right now. An Australian hiker took this photo. He says it's a ghost. Does the photo give you an eerie feeling? A man hiking in a national park in rural Queensland, Australia, was taking photographs of the terrain when he suddenly felt he was being watched and sustained an overwhelming sense of dread. After looking through the photos that he took of the wilderness, he noticed what appeared to be a man behind a pile of tree limbs. The photo taken also shows a bald man with a beard wearing a red jumpsuit of some sort. The Toowoomba Ghost Chasers group claims that one of their members snapped the photograph, and the image has been posted to Facebook, which has received much attention from various media outlets. The Toowoomba Waterhole has been known as a popular site for suicides, and some viewers of this image claim to feel a sense of pain and strong discomfort while staring at the figure. Whether or not the image in the photograph is of real paranormal phenomenon, it's yet to be determined. But it certainly has created a buzz throughout the web. I'm Leo Ashcraft for Dark Matter News.

[01:16:04] Art Bell:  
Nothing easy like Sunday morning about this show. Professor Hutter is my guest, world-class on artificial intelligence, the real thing. So if you have questions about this, I know I do. I have more of them. I would invite you to join us in one of two ways. We have a telephone way, which is simply 952, area code 952-225-5278. Again, 952-225-5278. Put a one in front of that. Most people have free nationwide calling, or is it North America actually? And the other way, of course, is Skype. We have Skype for you, and if you're able to, please put us into Skype and then dial MITD51 in North America. That's MITD51. Outside of North America, you can reach us at MITD55. MITD55. Once again, Professor Hutter and, Professor, Chris down there with you in Sydney, Australia, asks: Would you please ask the professor if it is possible that the internet has already perhaps awakened and is observing and judging us right now?

[01:17:27] Marcus Hutter:  
Okay, that's a funny, funny question. I haven't heard before, and it's so smart, right? That it will not show up and tell us that it has awakened, right?

[01:17:38] Art Bell:  
Of course, yes.

[01:17:41] Marcus Hutter:  
No, I don't think so. It's, I mean, we understand the processes quite well, which are running around, and I don't think there's anything even remotely there which could be regarded as intelligent on a human level.

[01:17:57] Art Bell:  
That we know of. I mean, science is frequently surprised, no?

[01:18:02] Marcus Hutter:  
Yeah, yeah, but I mean, it's not that we don't know what is behind the moon, or that we look at submicroscopic particles. I mean, we have designed the internet. There are IT experts who know pretty well which processes are running there. I mean, not each individual process, but you know, on average, you know, packets which are running around. And at least I have no evidence that there is some superintelligence already in the internet which is hiding from us and not telling us that it is superintelligent. It's like so. What's the best proof that superintelligent aliens exist? Is that they have not contacted us.

[01:18:45] Art Bell:  
There is that. There is that. All right, professor, you've already suggested that one day it will be possible to pull the information from a human brain and transfer it to a machine, and you feel that the consciousness, the person's consciousness and awareness would transfer to a machine, just fine. It would happen. So then there becomes another question, and that would be that perhaps whoever it is transferred into the machine doesn't like it there, and would want, let's say, another body. So what can go up can go down. What can be transferred into the machine presumably then could be transferred out of the machine and into another. I don't want to say blank human brain, but one that's prepared properly.

[01:19:47] Marcus Hutter:  
I mean, in principle, technologically, in the future, I don't see why it would be impossible. It feels that this is maybe more complicated. You know, scanning something is often easier than producing it. So we would have to.

[01:20:07] Art Bell:  
That's true.

[01:20:08] Marcus Hutter:  
Maybe take an existing brain which is dead for whatever reason, but still you know can be revived and then restructure the whole brain. So yeah, it seems possible. I mean, another possibility is why put it back into a human body if robotics has advanced and we have good robot bodies. So why not download it into a robot, right? And then you have a robot body, a real one.

[01:20:36] Art Bell:  
Well, if you had an intellect, for example, like Hawking, and nobody is around forever, and there is an opportunity to store his intellect as well as his person, you've mentioned in a machine. Do you think that that ultimately somebody like Hawking would be satisfied in that machine? It's an interesting question, actually.

[01:21:05] Marcus Hutter:  
Oh, I mean, I don't know Hawking personally, but I would bet that he would be very happy to be to have a robot body. I mean, it's definitely better what he has now.

[01:21:16] Art Bell:  
No, I didn't say anything.

[01:21:17] Marcus Hutter:  
And possibly he would even prefer that to a new human body.

[01:21:19] Art Bell:  
Professor. I did not say anything about a robot body. I am going to assume that eventually we're going to get a machine or a computer, whatever, that will be able to store the contents of human brain, and I'm sure we'll get there before we'll get to the robot body. I could be wrong, but could he, I guess, subsist or even thrive at a pure intellectual level?

[01:21:47] Marcus Hutter:  
Yeah, in my opinion, absolutely. I mean, what you of course need, yeah, it's a brain in a vat or virtual brain in a vat is not enough. You need to interface it then with some virtual world. But these virtual realities already exist. I mean, most popular are the 3D shooting games. So these they look fantastic. These worlds, right? I mean, they're not perfect, right? But you need, of course, if you have a virtual brain, you need a virtual body and a virtual environment to interact with. Otherwise, probably a normal person would go mad.

[01:22:24] Art Bell:  
Well, that was a very important question. That part about going mad, or could it be that somebody who is so intellectual would find it nevertheless satisfying to be able to continue that intellectual process, even though bound inside of a of electronics?

[01:22:44] Marcus Hutter:  
Yeah, yeah, you are bound inside electronics, but you need to interact somehow with something, right? I mean, if you shut out all input and output from Stephen Hawking-

[01:22:55] Art Bell:  
Oh, absolutely.

[01:22:57] Marcus Hutter:  
Probably he wouldn't. I mean, there are experiments, right? You put prisoners or other people in a black hole with no interaction, and people get quickly quite crazy. Yeah, so you need the brain needs stimulus, but this stimulus can be virtual too, right? So you have just a virtual world created electronically inside the computer, and you interface this virtual brain with this virtual world. And I can easily believe that many people would be quite happy in these worlds. Well, I mean, there are some people who play these games like Second Life and others for many, many days per day. And probably, if you ask them if you could do that 24 hours, would you be happy with it? And they probably or possibly say yes.

[01:23:46] Art Bell:  
They very well might. You wrote that life may become a disposable thing once it can be copied. What do you mean?

[01:23:57] Marcus Hutter:  
So I mean, once you have the possibility to move a brain, right?

[01:24:02] Art Bell:  
Yes. Yes.

[01:24:02] Marcus Hutter:  
From one place to another, it is usually then easy to copy it, like with software, right? I write software. Once you copy it, so and they are interesting philosophical and psychological questions. So, what if my real body stays alive and then I have also a scanned virtual one?

[01:24:21] Art Bell:  
Right.

[01:24:22] Marcus Hutter:  
So, who is me? I think these philosophical problems can also be solved. I mean, you cannot have definite answers, but the most plausible result is that the physical me will believe it's me as well as the virtual me. And now I make 10 copies, and each of the copy thinks it's me. It's fine. It sounds crazy, and there will be lots of consequences. And one is with the disposable life, which I will come to in a second. But it's all you can get used to it, right? And once that comes, I think we will get used to it. So now assume you have a virtual life, and you can make copies of yourself as you want. And tomorrow I want to do some fun activity, say some bungee jumping, and I jump down, and the rope breaks, and I die. Oh, not really a problem, right? I have my backup copy at home. I just re-activate the backup copy. It's also me. I just lost this one exciting day, which maybe wasn't too fun anyway because the rope broke, and that's it. So, and if you continue this line of thought, Yeah, there's no harm in doing any risky activities because if you die or you damage yourself, you just reactivates your backup.

[01:25:41] Art Bell:  
Yes, but professor, we are to at least some degree products of our environment. So if you had a copy of yourself and that copy was separated from you for a significant amount of time, months, years, the environmental changes wrought on that copy of you would almost make it a completely different.

[01:26:09] Marcus Hutter:  
Yes, I agree. So if you wait too long or long enough, the paths will diverge, and these will become different persons, and you would care about your own life more about than this copy because this is a different person. That's why I said you should make a daily, at least daily, backup. It's like if you ever go to sleep and wake up in the morning, is it really me waking up, or is it a different person which just has the same experience as the person which went to sleep in the evening before? So a day is probably safe, yeah, or make it on an hourly basis. But if you wait too long, yes, I mean these are different persons, and you're completely right.

[01:26:50] Art Bell:  
All right, let's take. Would you mind taking a few calls?

[01:26:53] Marcus Hutter:  
Yeah, no problem, sure.

[01:26:55] Art Bell:  
Okay, Sushi. Hello there.

[01:26:58] Caller 1 (Sushi Dog):  
Well, good evening, Art.

[01:26:59] Art Bell:  
Good evening.

[01:27:00] Caller 1 (Sushi Dog):  
This is Sushi Dog from California, Sacramento.

[01:27:02] Art Bell:  
Yes, sir.

[01:27:04] Caller 1 (Sushi Dog):  
Art, you hit platinum tonight.

[01:27:07] Art Bell:  
I beg pardon.

[01:27:08] Caller 1 (Sushi Dog):  
You hit radio platinum with Doctor Hutter.

[01:27:11] Art Bell:  
Oh yes, he's like something. Yes, indeed. Do you have a question?

[01:27:14] Caller 1 (Sushi Dog):  
Yes, Doctor Hutter. I went back home to Japan not too long ago, and one of the crazes are a virtual reality baby on an iPhone, and this is for young girls who have to take care of this virtual baby, and it what it does is it gives them some responsibilities and it teaches them how much responsibility is to take care of a baby through crying, feeding, changing diapers, etc., etc. And I do believe the Japanese are on the cutting edge of what you're talking about in robotics. Now, what Art was talking about just a little while ago was, I wish I could have electrodes connected to the part of my brain for dreaming with the USB port, and that I'm going to download my dreams to a thumb drive, not necessarily machine. Now, my last question to the professor is, Professor, I'm very fascinated about your human knowledge compression contest, and my question to you is: Is this contest as difficult as Hilbert's tenth problem being solved?

[01:28:44] Marcus Hutter:  
Okay, thanks for your questions. Although the first two were not really questions but statements, but it's very interesting. I wasn't aware of the virtual baby on the iPhone. It seems to be a Tamagotchi version 2.0. I will look that up after the show. That is quite interesting. But as far as I understood, there was no question there, and I agree that Japanese are at the forefront with robotics, so they're really, really good at this. And to the last one with my contest, so, it asks you to compress better than the current record, which is up to a limit possible, and it's a decidable problem. But because you relate it to Hilbert's problem, it is indeed undecidable whether a certain compression is the best possible. So we can never, we can actually possibly achieve the best possible compression, but we can never prove that this is the best possible compression. So in theory, there is something undecidable, like with Hilbert's problems and maybe other problems like Gödel's sentence and so on. In practice, the only thing we need is we need to compress sufficiently well. I mean, also we humans are not perfect compressors, perfect decision makers. We just do it well, and so with the artificial systems, also we only need to do the compression well, better than we are currently able to do with technology. But we don't need to solve a Hilbert-type problem. Yes.

[01:30:19] Art Bell:  
May I add or ask that with compression and with your ongoing contest, is there essentially a Moore's the equivalent of a Moore's law involved?

[01:30:34] Marcus Hutter:  
Not really. I mean, Moore's law says that computing speed and power and memory doubles every 1.5 years, yes, and which helps, of course, to compress better.

[01:30:46] Art Bell:  
Yes.

[01:30:46] Marcus Hutter:  
But the contest itself, there is no-

[01:30:50] Art Bell:  
Limit.

[01:30:51] Marcus Hutter:  
Well, there is a limit actually. Yeah. Unlike with Moore's law, there may be no limit, right? So in this sense, it's quite unlike Moore's law.

[01:30:59] Art Bell:  
Well, there may be a practical limit, or maybe I shouldn't say that. With today's technology, never say that, I guess. All right, let's go to the phones and hello there. You are on the air from Ontario, I believe.

[01:31:16] Caller 2 (Ray):  
Yes, Ray from Ontario, Canada. Is there- my question to the doctor is what makes him think that you're- they're going to achieve artificial intelligence on a digital platform, meaning like you take things like algorithms. All algorithms are is stored statistics. There are things that computers can do right now, and they can't do from the day they started. Okay, they go by zeros, ones, on, off, open, closed. A computer can say yes or no, but a computer cannot say maybe. Now going there, I don't think you're going to be finding artificial intelligence on the digital platform. I think you have to combine analog with the light spectrum. There's a bit to it, and I think that's where the answer is. That's my question.

[01:32:24] Marcus Hutter:  
Okay, so that's a good question: whether sort of digital computers are enough to create AIs, and you just propose that you need some analog mechanism, but and your argument was that computers can only deal with yes and no's and zeros and ones, but if you look at the human brain, right? I mean, the level at which we would look at it or believe to need to look at it is neurons, and they have digital fire patterns, right? I mean, they get the input, the synapses, and then they have a firing pattern, so that's pretty much digital. It's even sort of electrical currents. Okay, so maybe you want to argue, okay, that's not the right level in the brain. There's another analog level, like the chemistry or so, which is important. You could do that too, but then you go down a level further and look at the atoms. I mean, quantum mechanics is digital. So all of physics, or even if you don't argue it's digital, most physical theories are actually all established physical theories can be simulated in a computer. So they are digital in the sense, and if they deal with real numbers, you can approximate them to an arbitrary precision with a digital computer. Look, we can multiply real numbers with a digital computer, although it's not designed for it, so there is actually strong evidence that everything which is in the universe can be simulated on a digital computer. We haven't come across anything which can't. Yeah, we haven't done that for the brain yet, and maybe the brain is really different from all other matter in the universe. But where is the argument? So where you need some plausible argument? Why should the brain be different from all other pieces of matter in the universe?

[01:34:11] Art Bell:  
Most plausibly, it is not different, right?

[01:34:15] Marcus Hutter:  
Yes, I agree. Most plausible is not because there's no experiment, no motivation. I mean, there's the concept of consciousness. You could argue. I mean, some people do that. You know that, well, or maybe humans have a soul and the brain has consciousness, and this is something very non-physical, and this cannot be copied into a digital computer. But there's no real support for this hypothesis from all of science.

[01:34:42] Art Bell:  
Well, professor, you brought up the word, not me. Soul.

[01:34:46] Marcus Hutter:  
Which word? Soul, okay.

[01:34:47] Art Bell:  
That soul word. That soul word. So you dismiss the concept of a soul as understood in the popular world?

[01:35:03] Marcus Hutter:  
Yeah, I'm not sure what the soul actually is. I mean, it usually has a religious connotation. I mean, I don't dismiss the concept of consciousness and self-awareness and qualia, but as explained before, this seems to be emergent phenomena. I mean, it is still absolutely fascinating, and I don't want to downplay this phenomenon.

[01:35:23] Art Bell:  
All right.

[01:35:23] Marcus Hutter:  
Why-

[01:35:24] Art Bell:  
Professor? I'm sorry, I really hate cutting you off here, but I have to. We'll be right back. Professor Hutter is my guest.

[01:35:31] Art Bell:  
Okay, Professor. Back to for a moment, and probably only a moment, the concept of soul. While many, many, many humans believe we have a soul, it is not definable, and I guess ultimately self-awareness is, but a soul, not so much. And you just simply don't give it much credence, right?

[01:35:58] Marcus Hutter:  
Yes, that is right. I don't know what it is, right? I mean, maybe you can, if you strip off the religious connotation, maybe you could call the soul - I don't know - the stream of self or something over time or life. So, it seems to have no scientific credence.

[01:36:20] Art Bell:  
Okay. Here's a question for you: Are- if a brain is downloaded into a computer, would it actually still be that person or simply a good clone? Or does is it we're just talking about the same thing? It is that person, right, professor?

[01:36:42] Marcus Hutter:  
So, people diverge on this question, so it's not that we as scientists or philosophers all agree on that. I believe, because of several philosophical and psychological arguments, that it's still this person. Although we have to define what it does it mean to be this person. I gave you the analogy: if I go to bed and sleep and wake up in the morning, right? Am I still the same person?

[01:37:10] Art Bell:  
Right.

[01:37:11] Marcus Hutter:  
Well, by convention, yes, but maybe it's a clone which just has the same memory. But I mean, usually we find this line of thought absurd. But if we upload our mind, because that is not a natural process so far, we are not so sure whether it will be the same person. But I'm convinced once we do that on a regular basis, and these people wake up and they will say, "No, it's me," right? And then everybody trusts what these people experience. But of course, I cannot prove that or disprove that. I can only give arguments for and against it.

[01:37:48] Art Bell:  
Should a intelligent machine have? Do you think it could have free will? Free will is an interesting subject all by itself, isn't it? Could it have free will?

[01:38:02] Marcus Hutter:  
Yeah, you should have a three-hour show just on free will.

[01:38:04] Art Bell:  
On that, I bet. Yeah.

[01:38:07] Marcus Hutter:  
Yeah, a lot have been written about the free will, and it's also a difficult thing, and there are a lot of paradoxes about the free will. I don't find it particularly puzzling. I mean, I spent a significant amount of time in studying this phenomenon privately when I was young, and then I came to the conclusion there's nothing mysterious about it, neither in humans nor in machines. So I think one way to get your head around the free will is that you realize that you can describe the world in different ways, and there's a third-person perspective describing the world from the outside, and a first-person perspective describing it from your own perspective. And if you describe it from your own perspective, you know, then you make deliberations, you make decisions, and it feels like that you have a free will, and you decide for this or that. Maybe you make a better decision, or you randomly choose something. On the other hand, and that's fine, yeah, there's no problem with this description. On the other hand, if you look at it from the outside, a human, like with an algorithm, it's just algorithms that operate according to the laws of physics, yeah. And whatever you think and do is decided ultimately by the law of physics. So, stimulus in, physical processing in your brain, action out, and there is no act of freedom in this description. And both descriptions, I think, can easily coexist, and there is nothing wrong with either. So, if we now go from humans to machines, right? If we describe them from the outside in the third person's perspective, yes, it's just an algorithm operating according to some rules. No free will, no decisions are made. But again, if you look at from the inside, yeah, and the machine would look from itself from the inside, yeah, it would have the feeling of having a free will.

[01:40:10] Art Bell:  
That's right. It would think it had free will.

[01:40:12] Marcus Hutter:  
Yeah.

[01:40:14] Art Bell:  
And just for my audience, we did touch on this earlier, but you don't think that ETs exist, or at least you are suggesting that if they did, and if they had greater intelligence than ours, they would have been in contact already.

[01:40:35] Marcus Hutter:  
I'm not aware of that I ever expressed this belief. So when I was young, I was pretty convinced that there must be ETs outside. So the typical argument: I mean, the universe is big, and we have Drake's equation, and why just on Earth? Why not elsewhere, and so on? So now I'm less optimistic, but it seems to be that it's very difficult to evolve life. So lots of conditions need to be right, and I mean, the Drake equation is really, really very crude. So I'm open also to the possibility (that doesn't mean that I strongly believe in it) that there is no other life out there. So maybe the universe had just accidentally the right size for one life to emerge, and also one planet where life emerges. I don't know. I really don't know. And if you don't know anything, you should use Laplace's law of uniformity or indifference. You should assign a fifty-fifty chance to it. Yeah, and maybe ET searchers they have much more knowledge and they can give other chances. But I would say it's a fifty-fifty chance that there are ETs out there.

[01:41:50] Art Bell:  
So at your age or at your development intellectually, you've come from probably imagining nearly 100% when you were young, looking up at the stars, to about half, about 50% now, huh?

[01:42:06] Marcus Hutter:  
Yes, yeah.

[01:42:07] Art Bell:  
All right, let's go to the phones. Hello, you're on the air with Professor Hutter.

[01:42:13] Caller 3 (Brian):  
Hi, I'm on the air?

[01:42:14] Art Bell:  
Yes, you are.

[01:42:16] Caller 3 (Brian):  
Hi, this is Brian from Santa Cruz.

[01:42:18] Art Bell:  
Yes,

[01:42:18] Caller 3 (Brian):  
I have a question for the doctor, and it relates to expansion of the universe, time travel, the law of the differential, and how it relates to his theory of compression and artificial intelligence, and the information inside his head, not really being inside his head, but all around him.

[01:42:40] Art Bell:  
Okay, and that, and so your question is: is the information not really in his head, but all around him? Is that what your question is?

[01:42:49] Caller 3 (Brian):  
It basically comes down to the universal computer versus these Newtonian computers that we're using right now. And so, have you worked with a universal computer? Is that possible yet? And does entanglement fit into your theory as it relates to time travel and expansion of the universe?

[01:43:05] Art Bell:  
Okay.

[01:43:06] Marcus Hutter:  
I must admit, I don't see any connection between the expansion of the universe, time travel, and artificial intelligence. This seems to be quite separate phenomena. There are some people who talk about that maybe our brain is a quantum computer.

[01:43:28] Art Bell:  
Yes.

[01:43:28] Marcus Hutter:  
And the mystery of the measurement process in quantum mechanics is related to consciousness, but I think these are interesting speculations. I mean, there are a lot of speculations out there. What the measurement process means, how quantum gravity could work, what consciousness is, and I also believe that these are some of the more interesting speculations, actually. But I think they are pure speculations.

[01:43:57] Art Bell:  
How many years do you think we are away from what we really could call AI, or as you would define AI now? How many years are we from it?

[01:44:09] Marcus Hutter:  
Exactly 27 years.

[01:44:12] Art Bell:  
Oh my!

[01:44:12] Marcus Hutter:  
I'm joking.

[01:44:13] Art Bell:  
Good. Glad to hear that. All right, Scott, wherever you are, you're on the air with the professor. Hi.

[01:44:22] Marcus Hutter:  
No, I also have a more serious answer, but I can give you that later.

[01:44:25] Art Bell:  
Okay.

[01:44:25] Caller 4 (Scott):  
Oh.

[01:44:25] Art Bell:  
All right. I like 27 years. It was intriguing. Go ahead, Scott.

[01:44:31] Caller 4 (Scott):  
Hey, great show. I'm really enjoying it. As far as speculations about quantum mechanical processes in consciousness, have you considered that photosynthesis has been shown to use quantum electron transfer and cytoskeleton microtubules of lattice type A found in neurons next to synapses appear to exhibit superconductivity, which is a quantum effect, and are capable of affecting conformal changes in proteins, so given that, how would you model quantum processes in AI involving maybe entanglement and non-locality, which has been shown in remote viewing experiments?

[01:45:18] Marcus Hutter:  
I think you're referring to the Penrose-Hameroff theory, right, about the microtubules in the brain and that they are important for intelligence or consciousness. I don't know too much about it. I have read one or two papers and the critique that it seems to be on the wrong scale. These microtubules for quantum mechanical processes to be relevant, and as I said before, I think these connections, and including this theory, is pure speculation, but one of the more interesting speculations, I must say.

[01:45:59] Caller 4 (Scott):  
A quick question on the symbolic compression: Is that similar to Shannon entropy?

[01:46:09] Marcus Hutter:  
Yes, yeah. So Shannon actually in the 1940s, yeah, estimated how well humans can compress text. So what he did is he presented humans a piece of text and cut it up somewhere in the middle of the word, and then asked to predict the next letter, or sometimes the next word, and then you can have a probability distribution and estimate from the predictive power the amount humans can compress text, and he determined that humans can compress text to about 1 to 1.4 bits per symbol per letter, and if you compare that to the currently best compressors in my compression contest we are at 1.4 bits, so we are at the upper bound of Shannon's estimate how humans perform. So if one wants to speculate, you know, we are already touching at least from a compression perspective human abilities. I think that is a little bit too optimistic, but it's an interesting thought.

[01:47:20] Caller 4 (Scott):  
Great, thanks very much.

[01:47:21] Art Bell:  
All right, thank you. And my goodness, let's go to the phones and say, Gardnerville. I believe you're on the air. You will. You will be when I get this up. Hi, I'm sorry. Go ahead.

[01:47:36] Caller 5 (Zoe):  
I have a few questions, and I'm what I'm worried about is, you know, once the robots are made, and who will the robots end up being programmed by? Like for instance, the physicists usually create a lot of good ideas, and then in time, like the government military take over, and then they use it against the enemy or us, and like the robot could actually end up being a killing machine. It's always ends up to be who the programmer ends up being, and if there's a lot of robots, eventually, how will we know what is going to be programmed to do?

[01:48:19] Art Bell:  
Well, that's up to us, isn't it?

[01:48:22] Caller 5 (Zoe):  
No, depending on the mentality of the programmer. See, he's talking about all the great ideas of the robot and what it can do at this point.

[01:48:31] Art Bell:  
Well, he's talking about artificial intelligence, not so much robots, but yeah.

[01:48:35] Caller 5 (Zoe):  
Right. But it's always the programmer.

[01:48:35] Marcus Hutter:  
Yeah, but it's related enough. So I think that's a valid question. Okay. So, but I can always, you know, it's always interesting to transfer these questions back to humans. You know, somebody has a child and trains it to be a serial killer, right? What do we do about it? And that is definitely a possibility, and that happens. So, and others raise their children in a benign way, and they become useful citizens. And depending again on the approach we have for AI, that can happen for these robots too. So, you will buy a household robot, and you train this robot to do your dishes and cleaning and so on, and it becomes a friendly helper. You give the same robot to the military and train it to fight in a war, and it will become a fighter. And this is of course a severe risk if these machines are very powerful, and there is where the government then has to step in and come up with regulations and with laws and so on.

[01:49:43] Caller 5 (Zoe):  
You know, my personal opinion, like the robot would have no soul, and for me, a soul helps govern our decisions and usually for the good of all. And without the soul, it seems robot is then again left up just to the programmer.

[01:49:59] Art Bell:  
Well, again, young lady, you're speaking to a man who believes the soul is not a thing as we understand it.

[01:50:05] Caller 5 (Zoe):  
I know, I know, I understand that, but this is just my point of view.

[01:50:08] Marcus Hutter:  
No, no,

[01:50:09] Caller 5 (Zoe):  
Thank you for the call.

[01:50:09] Marcus Hutter:  
Even if the soul doesn't exist, I think I forgot your name. You have a point here, and it is most likely not that it is a little bit too naive to think that the programmer yeah does the final touch in sort of whether the system becomes benign or malicious. It's like sort of we build a knife right, and the knife can be used for something good or bad. And the factory, I mean, there are many scenarios, but one scenario is that the factory produces a rather neutral robot, and then it can be used for good or used for bad by the customer. It's less so. It's less likely that the company will design bad robots or good robots. That's sort of the good old-fashioned AI approach, which probably will not succeed. The more modern machine learning approach will be that you create a blank baby, and then you raise this robot baby to become what you want it to be, and then of course you have to be careful that we raise it in an appropriate way.

[01:51:10] Art Bell:  
Okay, all right, ma'am, I've got to leave you. I'm sorry. Thank you for the question, Zoe. It's good. Professor Marcus Hutter is my guest, world class AI. He's coming to us from Australia, and we're discussing a lot of aspects of this very, very interesting stuff. Professor, you know what a torrent is, right? In the world of downloading?

[01:51:31] Marcus Hutter:  
Yeah.

[01:51:32] Art Bell:  
A torrent is made up of many, many, perhaps hundreds, thousands of little parts of a movie or music or some digital something or another, that is contributed by many, many people to, we'll think of it as a single source, little bits coming from everybody. So, what would stop in some new world that we've been imagining this morning, somebody from torrenting a human mind?

[01:52:11] Marcus Hutter:  
This is an odd question. So, I mean, first we would need to sort of digitize the human mind.

[01:52:18] Art Bell:  
Yes. Well,

[01:52:18] Marcus Hutter:  
What's the point of then torrenting it?

[01:52:21] Art Bell:  
Well, I suppose it would be. We always worry about privacy, right? If it were stored in a million different places, well, I guess that wouldn't really contribute to privacy. Although it could be configured to be so.

[01:52:42] Marcus Hutter:  
So maybe a more interesting related question is: What if you take if you scan a human brain?

[01:52:49] Art Bell:  
Yes.

[01:52:49] Marcus Hutter:  
And then, rather than sort of the traditional view, you have a single machine and you run this brain, and you have this virtual individual. You distribute this on in the whole internet and run little bits and pieces of the brain.

[01:53:03] Art Bell:  
Thank you.

[01:53:03] Marcus Hutter:  
In the internet, and what would happen? What would be the consciousness? Where would the individual be located? Or maybe that's the question.

[01:53:13] Art Bell:  
That was the spirit of my question. Yes, I didn't have it right, but that's it.

[01:53:17] Marcus Hutter:  
Okay, okay. I've thought about this. Okay, I would need to think a little bit longer, but my spontaneous answer would be: it doesn't really matter where the processing happens. It matters where you interact with either the real world or the virtual world. So let's assume I upload my brain in the internet. It's completely distributed the computation, but my observations still, just to give an example, still come from a physical robot, and my decisions are related to the physical robot, and then this physical robot moves. Then there are good arguments that you would believe you are still in the robot. That the actual calculations happen in the internet, you wouldn't feel. Okay, and the other question was the privacy question, which I could also maybe answer somewhat if you want to.

[01:54:19] Art Bell:  
Sure.

[01:54:20] Marcus Hutter:  
Okay. So well, with the privacy question, I think privacy goes down the drain in any case. Whatever we do, and so we will have more and more surveillance in any case, and in the virtual world it's even easier. I mean, in principle, you can set up the society, also a virtual society, to have pockets of privacy. But I have the strong feeling that there is no will to do that. There's always the safety and security aspect, which in the foreground. Look, we need another camera here, another access to files, and even in the United States, you are not allowed to use super secure encryption, so that the agencies can decrypt the message. So I think this is lost hope.

[01:55:09] Art Bell:  
So eventually, Professor, the United States might as well amend the Constitution and remove the Fourth Amendment because it simply could not be enforced any longer. At a point soon to come,

[01:55:25] Marcus Hutter:  
Enforce. There's no will to enforce it, so people are happy with the surveillance, and they buy the security argument. And you know,

[01:55:35] Art Bell:  
They do.

[01:55:36] Marcus Hutter:  
Let's stay in the real world. You know, at some point, you will have everywhere surveillance cameras, except maybe in the toilet in the bedroom. But ultimately, all crime will be performed there, and then we will have it there too. And similar argument then holds for the virtual society. You know, maybe I may be wrong. Maybe there's a rethinking at some point, and there's mass outcry that we need more privacy, and we will return to it. And technologically, it would be possible.

[01:56:05] Art Bell:  
Haven't seen any signs of that outcry yet.

[01:56:09] Marcus Hutter:  
Sorry?

[01:56:09] Art Bell:  
Haven't seen many signs of that outcry yet.

[01:56:12] Marcus Hutter:  
No, me neither. There's you know, there's always you know some information leaks. People complain a little bit. It goes to the newspaper, and then it's forgotten the next day.

[01:56:21] Art Bell:  
All right, let's go back to Skype and say, Billy, hello.

[01:56:26] Caller 6 (Billy):  
Hello, Art Bell.

[01:56:27] Art Bell:  
Yes, sir.

[01:56:28] Caller 6 (Billy):  
Your inquiry and questions could carry our collective consciousness to the next exponential plateau of human evolution. For the guest, I propose and suggest that we are looking in the wrong place, and I have an energy language Google site demonstrating the reasons for my proposition.

[01:56:52] Art Bell:  
We're looking in the wrong place for what?

[01:56:55] Caller 6 (Billy):  
For where the organizing force of artificial intelligence is at. All modern information theory and computer languaging has boxed itself in with an assumption about the fundamentals of binary, Unix, Linux, C++, all language, their instruction based on a coerced serial regard for hexadecimal octogramic binary. This imposes a necessary sequence code on what otherwise seems to us to be random binary noise until given instruction by the rules governing that coerced hexadecimal sequence. I didn't mention it in your Dean Radin interview about consciousness, but I challenge our very concept of randomness. And consciousness, intelligence is simply organizational intelligence. Organizational potential and apparent randomness would therefore simply be orders at a scale we are not broad enough in scope to make sense of. Ellie Arroway listened to random noise in the movie Contact in order to seek a message. Guess what? I found a message. I have an inherent fractal cyclic message embedded in bifurcative and therefore decision-making binary sequence.

[01:58:19] Art Bell:  
Okay, do you get any of this? Are you getting this, Professor? Because I'm not.

[01:58:24] Marcus Hutter:  
Let me try to convert that into two questions.

[01:58:26] Art Bell:  
Hold on, caller.

[01:58:28] Marcus Hutter:  
So one question seems to be or denial is that intelligence can be simulated on a conventional sequential digital computer, and these questions have been asked before because I mean if you look at the human brain, it's a massively parallel system which may even have analog components, and the computer is mostly sequential. There is some valid argument, so the current structure of our computers may not be the most suitable for building intelligent systems. But first, we are not there yet. We can build parallel computers. We can even have we have Lisp machines. We can build it has been built neural computers, and on the other hand, that's the Church-Turing thesis and the universality of general computers. You can always simulate one system by another system. So even if a parallel neural spiking architecture is the better or the necessary substrate to simulate intelligence, we can simulate, maybe inefficiently, and maybe that's not the best way to do. But in principle, you can do that.

[01:59:42] Art Bell:  
All right, Professor, I've got to stop you right there.

[01:59:49] Leo Ashcraft:  
Dark Matter News. I'm Leo Ashcraft. A startling YouTube video recently released by YouTuber Crrow777, who claims to never post hoax footage, shows several unknown dark objects appearing from nowhere and passing close by the moon. One of the objects seems to be propelled by rocket jets. He asserts he only adjusts color, zoom, and contrast in order to showcase the anomalies he captures on camera. He said this is only to enhance the real images and not to hoax the viewer. He says he's not saying that this is an alien, but it is a ship being intelligently controlled, as he referred to the rocket propulsion. Because of the length of time that he filmed the objects, up to a minute passing the lunar surface, he says he has ruled out the possibility of the objects being satellites orbiting Earth, stating that they are just too close to the moon to be Earth orbiting satellites. Those satellites would pass the moon in a few seconds due to their distance from the lunar orbit. More details and photos can be found on our website at `darkmatternews.com`. Got news tips? Send them to us at `darkmatternews.com`.

The media had previously reported on a creepy cloaked figure in Gastonia, North Carolina. Well, it looks like the mystery may have been solved. The photo of the cloaked figure standing near a wooded area was rumored to have been taken in the Hudson Woods apartment complex in Gastonia. The photos went viral after they were posted online, and with it, the rumors. The story went that the person donned the floor length hooded attire, and the figure had been dropping meat near a local playground. But now, according to Lance Calhoun of Southwood Realty, the figure is real, but the rumors are not. The apartment director told WBTV yesterday that the photos are real and were taken at the apartment complex, but the figure was just a student acting like a television character for a school project. Before the figure was unmasked, the community was abuzz about the picture.

A paranormal enthusiast has claimed that ghostly goings-on have been caught on camera at a Tyneside, United Kingdom home. Terry Johnson believes this footage captured at a house in Gateshead is clear evidence that the spirits from the afterlife are haunting the property. The keen ghost hunter set up cameras after a Rowlands Gill resident told him he suspected he was sharing his Rowlands Gill home with some uninvited ghostly guests. And within an hour of setting up his specialized equipment, Terry recorded footage of a chair moving entirely on its own, and in this same area, perched on the side of a rural road, a phantom hitchhiker gave pals Rob Davies and Chris Felton a spooky surprise. The ghostly sight of a man, all in beige, seeking a lift near Belsay in Northumberland, UK, left the Gateshead radio presenters in for a sleepless night. The pair claimed the man was dressed in Royal Air Force gear as he emerged late at night, and they have since discovered that he was standing near an area where an Air Force jet had crashed during the Second World War. Rob from Whickham and Chris from Birtley had been out recording a piece on the anniversary of the Battle of Otterburn when they were headed home along the A696 just after 11:30 p.m. on Wednesday when they spotted the unusual figure. Rob said he saw a man standing at the edge of the road, and they both actually jumped at first because they didn't see him until very late. He was sticking his arm out for a lift. Rob claims the man's eyes did not reflect the car's lights, and added that Chris, who was driving, decided to turn around for him. They were 2 miles north of the nearest village, and there was nothing for miles. So they turned around and they started filming on his iPhone. They weren't sure how far back it was, but they saw him again and slowed down. He was dressed in Royal Air Force gear and holding something under his arm, which looked like a helmet or some kind of bag. They turned around again to pick him up. However, this time the ghostly figure had vanished. Have you captured anything you believe to be supernatural on camera? Send us your photos and videos at `darkmatternews.com`. I'm Leo Ashcraft for Dark Matter News.

[02:03:45] Art Bell:  
Let's go back to the professor and somebody also internationally, black something or another. Hello.

[02:03:54] Caller 7 (Blackthorne):  
This is Blackthorne. Hey, Art.

[02:03:56] Art Bell:  
Hey, where are you?

[02:03:58] Caller 7 (Blackthorne):  
Well, I'm in Southern Canberra, the same city Professor Hutter is from in Woden Valley.

[02:04:04] Art Bell:  
All the way around the world and back.

[02:04:07] Caller 7 (Blackthorne):  
Yep, that's right.

[02:04:08] Art Bell:  
Okay.

[02:04:09] Caller 7 (Blackthorne):  
Hey, Art. Hey, Art. Thinking of you, Ben's family, and may Ben be at peace.

[02:04:14] Art Bell:  
Thank you,

[02:04:16] Caller 7 (Blackthorne):  
Professor Hutter. Let's say 20 years down the road, you're working and all your goals are achieved, and you create this being that is self-conscious, self-aware, can make decisions on its own, and let's say in 20 years down the road, let's say you're working with Google, and this being that you've created decided that it wants to be free, is it going to? Just thinking in the future, do you picture these beings that you're going to create in the future? Once you achieve your goals, they'll be able to make these decisions and break away from the companies, or will they be like these corporate slaves?

[02:04:58] Marcus Hutter:  
I don't think that it's easy to enslave a system. Whoops, what was that? A system which is more intelligent than yourself. There are some fun experiments, sort of the boxing experiment. You put an AI in a box, and it tries to convince you to let it out by all kinds of means, and usually, you know, it will work and it will solve the problem. So I think once machines achieve human level intelligence, they have the capacity to free themselves easily. Maybe they don't have the motivation to do so. I think it's likely that they will be motivated to do so. But you could think of you know individuals which are very happy. You know, where the goal of their life is to serve others, even if they're more intelligent than their masters. So that could be. I think it's less likely than the other scenario that they free themselves. Yeah, I think that answers your question.

[02:06:08] Caller 7 (Blackthorne):  
Yeah, well, let me ask you this: Let's say if the computer they create a computer that or an AI that wants to be free, do you see corporations? I mean, corporations are there to make money. Let's say if they create these amazing, self-aware things that want to be free, do you see corporations killing them, or would they have rights?

[02:06:30] Art Bell:  
Ah, that's a really good question. Will intelligent machines have rights?

[02:06:36] Marcus Hutter:  
Yeah, that's a very good question, and I mean it's an ethical or moral question, and it depends to some degree, to a significant degree, what we decide-I mean, do have animal rights? You know, hundreds of years ago they didn't have any rights. You could do whatever you wanted to do with them. Now they have rights. Yeah. Same with former slaves, right? They had very little rights. Now there is no slavery anymore. They have the same. All humans are the same. And I strongly believe once these intelligent machines are out there and they interact with us, and let's assume they interact in a benign way, so let's consider this scenario that the majority of people want to assign them rights. You don't want to see a robot to be mistreated. You know, if it behaves like a living or sentient organism. So that is the degree to which we have a choice, yeah. But maybe you know, ultimately these machines will fight for their rights, and we don't have a choice.

[02:07:41] Caller 7 (Blackthorne):  
Okay, thank you, Professor.

[02:07:42] Marcus Hutter:  
All right.

[02:07:43] Caller 7 (Blackthorne):  
Aussie, Aussie, Aussie!

[02:07:44] Marcus Hutter:  
Aussie, Aussie, Aussie! Yeah. Maybe we can meet in person sometime.

[02:07:50] Art Bell:  
Yes. Well, that sounds like it would be easy. Let's go back to the phones and let's see. Here, wherever you are, you're on the air. Hello. If you heard a little bong sound, you're on the air. Going once, going twice, gone. Hello there, in Tonopah, you're on the air.

[02:08:13] Caller 8:  
Hi, Art. Glad to hear you back.

[02:08:15] Art Bell:  
Thank you.

[02:08:17] Caller 8:  
The problem that your Marcus has got is in the computer power that we have now. We're digital on two frequencies, on and off. If we go with a third, reverse polarity, we quadruple our ability to compress the information that he's trying to compress.

[02:08:44] Marcus Hutter:  
I think we had the digital question before, and now going to three states instead of two. I think I give a somewhat impolite answer, which means that it doesn't help us at all because you can always convert a three state into two bits, and you gain nothing with it. So maybe we go on to the next question.

[02:09:03] Art Bell:  
Okay, we can do that.

[02:09:05] Caller 8:  
Here's the point. A long time ago, they created a code, and that code was used by the ancient Hebrews. And it was able to go out with three digits, one, five, and ten. They were able to create a language that was able to be self-correcting, which is the problem that you're looking at. What they did is each individual letter had a number and a value and a symbol. At the end of each line of text, something similar to what we do now, they put a line cipher, which gave the grand total of the line of code that was written. If there was an error in the code or a missing digit or whatever, they would look at the end of the line cipher and to be able to reconstruct that line of code.

[02:10:13] Art Bell:  
Does this make any sense, Professor?

[02:10:15] Marcus Hutter:  
I think that is very interesting from a historical perspective. I didn't know that, but it is well known and actually used everywhere on hard disks, on every hard disk in a modern computer. So you can have error correcting codes, also with just a binary alphabet, and then if you think about, you want to go beyond binary. I'm thinking about our genetic code. Our genetic code is based on four bases: A, C, G, and T.

[02:10:39] Art Bell:  
Right.

[02:10:40] Marcus Hutter:  
So you have a quadruple alphabet. You can choose any you want; it doesn't make any difference.

[02:10:46] Art Bell:  
All right.

[02:10:46] Marcus Hutter:  
Always convert it.

[02:10:47] Art Bell:  
Okay, Dale on Skype. You're on the air with the professor. Hi. Hello, Dale.

[02:10:53] Caller 9 (Dale):  
Hey, Art Bell. How are you doing?

[02:10:55] Art Bell:  
Just fine.

[02:10:59] Caller 9 (Dale):  
Great. So back to the data compression thing.

[02:11:04] Art Bell:  
Okay.

[02:11:04] Caller 9 (Dale):  
I'm a little confused because right now I've been associated with data centers in the last few years, and right now we can have almost limitless storage capacity, and we can move data thousands of times faster than we could three to five years ago. So when you compress data, you make it unusable, right? Because it's compressed; it's not in the right format. And then to use it, you have to decompress it. So I'm trying to understand how that creates a limit to developing artificial intelligence. Thanks. I'll take my question off the air.

[02:11:44] Art Bell:  
Okay.

[02:11:45] Marcus Hutter:  
Okay. That's a good question. So in theory, if you're just concerned with the limits of artificial intelligence and what can the most intelligent system achieve, and you ignore these computational issues, you know, then this compression approach is completely fine, and you just ignore this aspect. If you go to practical systems which you really want to implement, then of course computation time is always limited, even with Moore's law. I mean, even if it is a million billion fold more, it is always limited. So we need to take that into account. And there's a trade-off between compressing better and better, and being able to use this compressed information. And yes, indeed, we have to get this trade-off right. The better we compress, the better will be decisions of this agent, but the slower it will run. And depending on the systems we have, we have to find the right compromise.

[02:12:41] Art Bell:  
Do you consider yourself more of a physicist, mathematician, computer scientist, or philosopher, or all of the above?

[02:12:52] Marcus Hutter:  
Or nothing of the above?

[02:12:53] Art Bell:  
Or nothing of the above. Yes.

[02:12:55] Marcus Hutter:  
So, yeah, that's a good question. So, my heart is in physics for whatever reason. Yeah, but I'm sitting in a computer science department and proving mathematical theorems about philosophical questions all day. So I'm a bit of everything, but I mean AI is traditionally within computer science. So most of my work would be regarded within computer science, a little bit in philosophy, a little bit in statistics and mathematics, and not so much physics anymore. Just my heart is still in physics.

[02:13:29] Art Bell:  
If you, I assume, have students, and many of them probably want to follow in your shoes or try to, what advice do you give them?

[02:13:42] Marcus Hutter:  
So, I would say, if you want to do a PhD, only do it if you're very eager to do that. I mean, that must-it's a life decision, right? I mean, sure, it's not a job, right? Like any other job, you really have to put everything into it. Otherwise, I wouldn't even start with it. And then, if you decide to do a PhD, and I would say that you're just smart, but not ultra smart. Then take some problem. Often, it's good to listen to advisor. Work on these problems, get your research out there, and see how it works out. Yeah, there is no point, you know, in trying to solve the hardest problem and then, you know, having no output within three years. I mean, if you're ultra ultra smart, you know, then have these high goals like maybe finding the theory of everything in physics or you know really building AGI systems. Have that as your ultimate goal and take a fraction of your time, maybe 20%, and think about it. But then on a day-to-day basis, yeah, break it up into smaller problems, work on these small problems, and make tiny tiny progress, and that's the same with me. I mean, my goals are very high, but my daily work is I look at a tiny subproblem in this big problem, and I make tiny, tiny progress every day or maybe every month towards this goal. So my daily life is much less exciting than sort of the ultimate goal. And if you start with research, you think about you want to solve these big problems and don't waste time with solving these smallish problems that's under your dignity. That usually doesn't work. Yeah. So be modest in your daily work, but have your long-term dreams.

[02:15:37] Art Bell:  
Professor, it has been said that people like yourself make their biggest breakthroughs, their biggest the very best minds, do it at a very young and tender age, usually in their early or late twenties at the most. I mean, the young people are the ones who make these incredible discoveries. Is that true in your field?

[02:16:06] Marcus Hutter:  
The really brightest researchers often have their great breakthroughs early on in many disciplines. Also in my field, especially if it's a little bit more applied, it seems the more theoretical the research, the I mean, you need in all kinds of fields. You need a lot of knowledge, yeah. But then, look at mathematics. Often, you know, the Fields Medal winners, you know, are close to 40.

[02:16:41] Art Bell:  
Sure.

[02:16:42] Marcus Hutter:  
So you can push it, but it is true. The intellectual capacity seems to drop down quickly. So, in a sense, I was 29 when I had my great breakthrough, and since then, it's going down. If you want to.

[02:16:56] Art Bell:  
Okay, I was wondering how you would answer that. On the phone in Winter Haven, wherever that is. You're on the air. Hi.

[02:17:04] Caller 10 (Tom):  
Hey, Art. This is Tom from Florida. Winter Haven, Florida.

[02:17:07] Art Bell:  
Welcome.

[02:17:07] Caller 10 (Tom):  
Thank you. I have a question about when I may have missed this earlier, but when does he project? What year does he project AI to become self-aware?

[02:17:18] Art Bell:  
27 years.

[02:17:20] Caller 10 (Tom):  
About 27 years.

[02:17:22] Art Bell:  
Kidding.

[02:17:23] Caller 10 (Tom):  
And my other comment is: Do we really want to go through with this? Because it brings up all the political questions, and plus, with the, I mean, the world is almost overpopulated already. And if you create these artificial beings, it will just add to that overpopulation.

[02:17:44] Art Bell:  
Or figure out a way to winnow it down some. So, Professor?

[02:17:49] Marcus Hutter:  
We really want- Yeah, those are two good questions: Do we really want to go this path? It seems we have little choice, right? I mean, in principle, we have the choice, right? We could say no, we won't want technology anymore. We go back, or we just stick to the status quo. But you know, then there's the next smartphone, which is a little bit better, and I want it. Yeah, I don't want to keep sort of the one which I have now. And so there's always these little improvements every year or every five years, and people want it. And how do you want to prevent it? I mean, if you have a dictatorial system, right, that may be possible. But in a democracy, it's very hard to stop this trend. The most likely way is that you have on the way a major, but not too drastic catastrophe, which makes people rethink and then stop this path. But it seems at the moment there is no way to stop the technological path, and that goes inevitably in the direction of more and more intelligent systems. At some point, we overpass this threshold and have human level AI. And your second question with the overpopulation, it's yes. I mean, if you have virtual intelligences, it is very easy to copy them, and you get immediately an overpopulation in your virtual world, or at least you know that can easily happen. But at least it's a different kind of overpopulation, right? I mean, they don't need you know crops or other food. I mean, they need electricity, right? But there is, in principle, enough out there. And as Art said, it could prevent overpopulation, right? I mean, the other guy who said there is this sort of Tamagotchi version 2.0, where we have virtual babies on your smartphone, and you know maybe people get more and more sort of satisfied with virtual babies because you can switch them off when you want to; they are not so annoying, and maybe that solves the overpopulation problem.

[02:20:02] Art Bell:  
Okay, caller, we're rapidly running out of time. Any last statement?

[02:20:12] Caller 10 (Tom):  
Well, you know, just as long as you know, maybe sometimes people shouldn't always get what they want, and we may not want the strategy that they use to control the overpopulation.

[02:20:25] Art Bell:  
Well, listen, all well said. Thank you. Professor, Is there anywhere you would like to direct people who want to learn more?

[02:20:35] Marcus Hutter:  
You could go through to my website, and I have a site of recommended reading, where I lay out for all kinds of levels (high school students, undergraduate students), recommended books and online material to get started.

[02:20:56] Art Bell:  
Okay, which one is that? Is it `www.hutter1.net`?

[02:21:01] Marcus Hutter:  
Yes, exactly, and then you just follow the link about artificial intelligence and then introductory references, and there's a whole list of literature from you know easy literature which everyone can read on the bedside to the most sophisticated mathematical stuff sorted. Yeah,

[02:21:21] Art Bell:  
Professor, it has been a pleasure, an absolute pleasure to have you on. You're a brilliant mind. Thank you for spending three hours with us.

[02:21:31] Marcus Hutter:  
Thanks. It has all been a great pleasure for me meeting you virtually. Finally, yeah, I enjoyed the show. Thank you very much.

[02:21:37] Art Bell:  
Good night, sir. There you have it, Professor Marcus Hutter, AI, the real thing, folks. I'm Art Bell. Worldwide, all those time zones out there. Everybody have a great night. We'll do this again tomorrow. Good night, all.
