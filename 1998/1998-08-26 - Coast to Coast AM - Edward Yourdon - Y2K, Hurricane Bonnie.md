**Program:** Coast to Coast AM  
**Date:** 1998-08-26  
**Host:** Art Bell  
**Guest:** Edward Yourdon  
**Topics:** Y2K, Hurricane Bonnie  

[00:00:00] Art Bell:  
Good morning, or good morning, as the case may be, and welcome to yet another edition of the best in live overnight talk radio. Also, the biggest from the Tahitian and Hawaiian Islands out west, eastward to the Caribbean and the U.S. Virgin Islands, south into South America, north to the pole, and worldwide on the internet. Thanks to `Broadcast.com`. This is Coast to Coast AM. I'm Art Bell. Good morning. It's great to be here. This hurricane has done the worst thing. As far as I can see, it's still doing it. It's just sort of barely on shore, and for almost the entire day, I'm sure you've seen it, the hurricane at 14 miles an hour, then 10, then 8, then 5, now 0. Essentially, a walk right up to the North Carolina coast with half of the eye on land and half of the eye over water. It's the worst thing that can occur, and then on top of that is stationary. And so, what a hurricane does, of course, is it feeds off the water. That's how it gains its energy. And once wholly upon land, a hurricane quickly loses its poop. But this is the worst of all scenarios. It just sits there, half in, half out, dumping water relentlessly on North Carolina. So let me first tell you that there are thousands of people, many, many thousands of people. Let's try 240,000 people. 240,000 people out of power. The winds remain in excess of 100 miles an hour. Roofs are blowing off. Maybe your prayers worked. So far, no immediate reports of death or injury, serious injury. Forecasters are saying this storm could linger over North Carolina for a day or more, bringing up to 20 inches of rain. That's way too much. So in the first hour, I've got Ed Yourdon on next hour, and I debated whether we should go ahead with this or not. But I think we should go ahead with Ed Yourdon's appearance. But believe me, in this first hour, when I tell you I'm closing off the lines to everybody on all my lines except the people in North Carolina, there are some that may have phones left. There are some who may be able to tell us what's going on and how they're faring, and we can report to them as they're able to hear us. It may be their local stations have gone into the emergency broadcast mode. That probably would be my guess, but we are certainly reaching the people of North Carolina through various very long-distance signals. Although I must tell you, that's another item that I do I want to get out.

Let me read to you, please. From Reuters News, solar eruption causes geomagnetic storm on Earth. Solar winds blowing at more than a million miles per hour hit the Earth's magnetic field on Wednesday, sparking what U.S. government scientists say could be a significant geomagnetic storm. The U.S. Geological Survey said charged particles from a solar eruption hit the Earth's magnetic field around 3 a.m. Eastern, and the resulting fluctuations in the field could cause power outages, satellite failures, disruption in communication, and aurora borealis. Auroras are usually seen only in northern latitudes, but may become visible in the continental U.S. during this geomagnetic storm. In other words, we might see it even down here. That's the kind of storm we're getting slammed with. So you may see the sky turning green, blue, even red. A severe storm in March of '89 caused the collapse of the Hydro-Quebec power system in Canada, that left 6 million without power. So, this is a very serious solar storm. And by the way, I'm getting an awful lot of feedback on the sun. There really is an unusual amount of activity going on in the sun. I want to read you a couple of facts as I've got and tell you a little bit about that.

Art, in keeping with the stories of solar activity on your program, I noticed last night two major networks reporting encouraging people to wear sunglasses. Continental U.S. folks, or some kind of eye protection to protect one from the cumulative effects of UV radiation, maybe this is just synchronistic, but it could also be the media and government beginning to warn us. Or this, Art, my ham radio pals and I have been discussing the unusual intensity and whiteness, underline whiteness, of the sun these afternoons on the FM commute. I've never seen the sun in a context where I cannot even bear to look at it for an instant without actual pain in my eyes. Now, he goes on. Its radiance is felt through the glass, hotter than when I lived in the Mojave Desert. What is going on? Do you have similar reports coming in? Someone said the sun received a hit and produced ejecta recently after two comets spiraled in. True or not? Help. Well, yes, true. Not the current level of activity going on in the sun, but let me tell you what I did when I got this email earlier today. This is very unscientific, and you're going to have to be very careful. Don't do what I did. But I went out and I held my hand in front of my eyes and just produced a tiny little slit between two fingers, and I looked at the sun. And it's different, in my judgment. I didn't see any yellow component to the sun as this person who emailed me suggested. I didn't see any yellow component, and normally you do. The sun was bright white only. Now that's to my eyes, and I might be cockeyed in the way I'm seeing this. However, I called my friend, my boss, Alan Corbeth, and I said, "Hey, Alan, go take a look at this for me." You know, I read him that same thing, and he went out and did the old trick with a box. You can knock a little hole in a box and project on a piece of white paper the sun. You know, people do that. You can't look directly at sun. People do that when there are eclipses, so they can see the sun. I did it a dumb way with my hand, but same effect almost. The box is much safer. You put a little pinhole in the box, then hold the paper in front of the box, and it will project an image of the sun. But you know, he went out along with one of our engineers, and they both took an eyeball in that way of the sun, and they said the same thing. They said, "My God, it's all white." So it's just this isn't science. It's just an observation based on people sending me email and based on my own eyes, and not. Then one more note: I'm getting increasing numbers of emails on compass deviations. That may be due to the severe electromagnetic storm going on. I don't know. There's another hurricane out there, Danielle. I've got the article. Associated Press says Danielle follows in Bonnie's footsteps, and probably that's what she's going to do. Hurricanes tend to do that; they establish track and somehow or another. Well, this one could even

as well as a software engineering consultant, daredevil, parachutist, alligator trainer, sword swallower, Himalayan mountain climber, raconteur, advisor to Hollywood stars of ill repute, and he has a sense of humor. And he's written a bunch of books, including the Rise and Resurrection of the American Programmer. That has a catchy title: The Rise and the Resurrection of the American Programmer, and the Decline and Fall of the American Programmer. His latest, 1998 book, is of course Time Bomb 2000: What the Year 2000 Computer Crisis Means to You. From time to time, especially when embarking upon new software development projects, walks on water, leaps tall buildings in a single bound. Is quiet and demure most of the time. Knows that the men in black are armed and vigilant, and that such aberrant behavior might cause him be sent back home. Like poor old Elvis. It is widely known by mainframe dinosaurs, aging COBOL programmers, and Fleetwood Mac fans, as well as one or two outcasts in Redmond, Washington, as the lead developer of the structured analysis design methods of the 1970s. He denies all rumors that he wrote most of Bob Dylan's songs. Ed Yourdon is the man we need on tonight. He's the programming side. We heard from Gary North. Gary's an economist. Gary comments on the social implications of Y2K. Ed Yourdon is a programmer, so tonight we're going to talk about that aspect of it, and probably all the rest of it. Ed, welcome to the program.

[00:10:53] Edward Yourdon:  
Oh, it's good to be here.

[00:10:54] Art Bell:  
Really good to have you. And I hope I set that up right. In other words, Gary North came on and more or less scared the hell out of everybody, and amazed me with what he said was going to occur with Y2K. Now, you told me on the phone. See if you stand by this. That if Gary North is a 10 on the scariness scale, you're maybe seven and a half, eight, something like that.

[00:11:22] Edward Yourdon:  
I think that's fairly accurate.

[00:11:23] Art Bell:  
Yeah. So, for the believe it or not, there's a lot of people out there that are just now slowly. It's hard to believe, I know, but slowly coming to awareness about the whole Y2K thing and beginning to believe some of the press that it's finally beginning to get. So, if you wouldn't mind, give everybody the 101 quick overview on what is Y2K.

[00:11:50] Edward Yourdon:  
Well, I'm happy to do it. I think the even bigger problem is that nobody or very few people are connecting the textbook explanation to their own lives and businesses, but

[00:12:01] Art Bell:  
Oh, we'll get to that. Don't worry.

[00:12:03] Edward Yourdon:  
Yeah, the 101 explanation is fairly simple. Going back almost 50 years at this point, certainly 40 years, when computers were a lot more expensive and bigger and slower than they are now, by roughly a factor of 1 million to 1, we deliberately pulled every trick we could think of to squeeze computer programs into the least amount of storage space.

[00:12:27] Art Bell:  
This really goes back to even the punch cards, right?

[00:12:29] Edward Yourdon:  
Yeah, it actually does go back that far. So it even predates modern computers. But where it really started causing problems was in the late '50s and early '60s when you know banks and government agencies first began using computers as we now know them. And one of the most obvious tricks that we could pull to eliminate a bit of storage space was to chop off the first two digits of the year, because everybody knew it was nineteen something something.

[00:12:55] Art Bell:  
Sure.

[00:12:56] Edward Yourdon:  
And as a result, we now have an unbelievable amount of software that was developed originally in a very deliberate fashion to keep track of the year as just the last two digits. So this is ninety eight. Next year is ninety nine. And of course, the problem is that the year after that is zero zero. And while humans understand automatically that we really mean 2000, a lot of computers have been programmed in such a way that they're going to assume it's 1900 and begin misbehaving in a variety of ways.

[00:13:26] Art Bell:  
Okay. All right. So that's the basic, that's the genesis of the problem. Now, how culpable are you? I just read your bio. In fact, I should have read the whole thing to the audience, but it's very long. Your bio. It's got a lot of humor. It's really cool. Did you write that yourself?

[00:13:45] Edward Yourdon:  
Yes, I did.

[00:13:45] Art Bell:  
That's excellent. You obviously were a COBOL programmer. So I'm kind of wondering in your years back toward Fleetwood Mac and so forth. How culpable are you? Were you? When did you recognize this problem? Were you actually back there programming two digits yourself?

[00:14:07] Edward Yourdon:  
Not so much. I actually started off as a so-called systems programmer. I've got a math degree from MIT, and my early jobs were writing the computer programs to calculate sines and cosines and logarithms and things like that. Later on, I got involved in a few business applications where I was actually writing computer programs, and I'm sure that I've created at least a few of these year 2000 bugs, as have most computer programmers over the years that have been around for a while. Yeah, I mean I've been around for about 35 years, but the scary thing is that this is still going on even today.

[00:14:44] Art Bell:  
Sure.

[00:14:45] Edward Yourdon:  
There's-

[00:14:46] Art Bell:  
When did you discover when did it dawn on you that there was going to be a problem?

[00:14:52] Edward Yourdon:  
1972\.

[00:14:54] Art Bell:  
Really?

[00:14:55] Edward Yourdon:  
Well, you see, this is part of the folklore of the computer field that every everybody knew that things like this might someday cause problems. We didn't make much of a fuss about it because in 1972, the end of the millennium was still almost a lifetime away.

[00:15:11] Art Bell:  
Yeah.

[00:15:12] Edward Yourdon:  
But in those days, I was teaching some advanced programming classes and trying to come up with examples to convince computer programmers not to get themselves into this kind of trouble. You know, I said someday we're going to run out of area codes, and they all went, you know, to fall, to fall. Well, we have now. Someday we're going to run out of social security numbers, and they're going to have to add another couple of digits. That's really going to mess up a lot of computers. And the other obvious example, even in 1972, is that someday the two-digit year representation was going to get us into trouble. But if you were talking to a young programmer in 1972, you know half of them thought they'd be dead by now, and the main assumption that all of us made was that since the computer hardware was obviously advancing very rapidly from a technological perspective, we all assumed that most of the software we wrote in those days would be replaced within a matter of three, four, or five years, so that anything that had turned out to be a poor choice, such as that programming decision, could be redone, and that turned out to be unfortunately a bad mistake.

[00:16:22] Art Bell:  
Yeah. Bad mistake. The next most important thing to ask you is one of the first questions that I ask Gary North, and think this is critical. If everybody gets really freaked out and concerned and scared, and they apply all of the resources they can muster, beginning now, will we finish in time?

[00:16:50] Edward Yourdon:  
According to the best software engineering so-called metrics gurus, the answer is no.

[00:16:55] Art Bell:  
No.

[00:16:57] Edward Yourdon:  
There's a fellow by the name of Capers Jones, who's one of three or four people in the computer field whose entire career is keeping track of statistics about software and so on. And according to his work, and he's written a whole book on this, we went past the point of no return, so to speak, basically the beginning of this year. If at that point we had assigned roughly 80% to 85% of all the computer programmers available,

[00:17:25] Art Bell:  
Yes.

[00:17:25] Edward Yourdon:  
To work nonstop full time on this problem,

[00:17:28] Art Bell:  
Right.

[00:17:29] Edward Yourdon:  
We might have had a chance of finishing.

[00:17:31] Art Bell:  
We didn't do that, though.

[00:17:32] Edward Yourdon:  
We didn't do it, and we still are not doing it. One of the very interesting things about this whole mess is that even though it's now beginning to be described in somewhat crisis-oriented terms, the average American company is only devoting about 25% of its resources, and that's the big companies. I really should emphasize that the Fortune 500 companies, roughly 75% of the small businesses, are not doing anything whatsoever, nor do they plan to. But if you look at the Fortune 500 companies, 25% of their programmers are working on this problem, and of course that means the other 75% are doing something else, building new internet Java applications and so on. So it's clearly not yet being recognized as a true national emergency, notwithstanding all the talk. But even if that were to change tomorrow, it's now too late. And even if we finish, the other significant thing that we know from 30 years of history in the computer field is that even if we did finish, we'd end up with an enormous number of bugs, of software errors that they wouldn't really become evident until after the clock rolls over, because no matter how much testing we do, this stuff is so complex that we always miss something.

[00:18:43] Art Bell:  
All right, it's a little like trying to forecast a hurricane, but you're saying we're still not doing what we should be doing, and this is now almost September of '98. You know, this is asked for a social forecast, but I mean, do you think the crisis will deepen enough that they will begin doing the level of work that they should be doing? That it's already now really too late for anyway soon, or do you think we're going to come right up to nearly the year 2000 as the ball drops in New York, and it still hasn't really gotten underway large scale?

[00:19:23] Edward Yourdon:  
Well, the level of public awareness has been going up steadily. If you just look at the number of newspaper articles and so on, but that's not how businesses run things. Most businesses, of course, have annual budgets for all the various things they're doing. And as I said a moment ago, we're now spending about 25% of this year's computer budget in most of the big companies. The surveys I've seen suggest that by the beginning of '99, most companies will ramp that up to about 50% in this country. I don't know about Europe and South America, so they're generally much further behind than we are. But in terms of corporate expenditures, it'll probably take a pretty big jump at the beginning of '99. But what's really going to change things, in the opinion of several of us, is that we're going to go from the speculative opinion, which is really all we have available today, to objective reality, and this is a term Gary North likes to use as well.

[00:20:19] Art Bell:  
Yeah.

[00:20:20] Edward Yourdon:  
On April 1st, April Fool's Day next year, is the beginning of the financial year for Japan and Canada and New York State. That's only 217 days away now, and at that point, all of their financial computer systems, their pension systems, tax systems, anything that involves a fiscal year, is either going to work or not work.

[00:20:40] Art Bell:  
April. I mean, April 1st, they're going to get a full test of the kind. Only, it's not a test.

[00:20:48] Edward Yourdon:  
It's a dress rehearsal in a sense, and so far, the information that's been coming out of New York State is that they'll be lucky to get half of their mission critical systems finished. The legislature has not allocated enough money. The state has had trouble hiring enough programmers. All the usual problems. We have less information available about Canada and Japan, but I suspect they won't make it either.

[00:21:11] Art Bell:  
Well, I was going to ask you about. We'll get to the international thing. Russia, for example, really is taking this seriously, and their statement about Y2K was well. What we're going to do is wait until January 1, 2000, and see what happens.

[00:21:28] Edward Yourdon:  
That was the Russian Minister of Atomic Energy, by the way.

[00:21:31] Art Bell:  
Yeah, that's right. Yeah, that's right. Now that's going to rank up there with the top ten incredible statements of all time.

[00:21:42] Edward Yourdon:  
Oh no no, that's also the strategy of a lot of American utility companies. The official term for this is "fix on failure." Is we don't have enough time, we don't have enough money, we can't even find a lot of these so-called embedded systems. So we'll just wait and see what happens. We expect a failure rate to be fairly small, and besides, we have no alternative. So that's what's going on in this country as well as Russia.

[00:22:09] Art Bell:  
Well, from-

[00:22:09] Edward Yourdon:  
In the case of Russia, it's a little bit more obvious.

[00:22:11] Art Bell:  
Yeah.

[00:22:11] Edward Yourdon:  
But-

[00:22:11] Art Bell:  
Yeah. From a mid-level executive in any company, all the way up to the CEO, I know how American companies are. They're short-sighted. They're short-term profit-oriented, and what's going on here is that any anybody would be foolish enough to be brave enough to go in and order a gigantic budget in their company to be put toward this effort, the next quarter, of course, they'd be down and he'd be out, and that's what's going on, huh?

[00:22:44] Edward Yourdon:  
Well, that's how we got ourselves into this position. Now, you asked a moment ago when I and other programmers became aware of this. Well, basically, it was at the beginning of this decade that a lot of computer maintenance programmers could see that this was now a problem looming ahead of them, and they began going to their bosses in the '91, '92, '93 period, which unfortunately was a period of recession in this country. And they'd say to their boss, "You know, we really ought to get around to fixing this stuff. It's going to cost $2 million or $3 million."

[00:23:14] Art Bell:  
Yep.

[00:23:14] Edward Yourdon:  
And the boss would say, "Where's the return on investment? Where's the profit? Where's my bonus?" And that was it. And now, of course, is getting to the point where the big companies realize they have no alternative. I'm a Citibank is spending. Let's see, they just raised their estimate up to $650 million. But the alternative is no bank whatsoever. The small businesses are still going through this denial activity that you mentioned a moment ago, where any suggestion that might be made to spend the money now is going to get deferred until next year.

[00:23:49] Art Bell:  
All right, we're going to get into some specifics, but I want to tell you a short. You had to start to go, and there was a comet or an asteroid that couldn't be stopped that was going to hit Earth and destroy all life. And a lady called me, and we were saying, I wonder what the credit card companies would do in this case. And so the next day, this calls her credit card company and sincerely asks them what they would do. And she's put on hold, and she actually gets up the chain of command, the pecking order in this, I don't know if it was MasterCard or Visa, one of the big companies, and they actually came back and gave her an answer. And they said, "What we would do, ma'am, is we would continue to allow you to use your credit card up until the very last moment, based on the following: if the comet hits, it's all over anyway, and we're out of business and all dead. If the comet misses, we're in great shape because you've just put yourself in debt to the hilt. So the answer is, we would stay in business, and you could use your credit card.

[00:24:53] Edward Yourdon:  
Well, there's an obvious application of that to year 2000, and I suspect that is the psychology in some companies right now.

[00:25:00] Art Bell:  
Well, all right, good. Stay right where you are. We're now at the bottom of the hour, which, of course, we reach very quickly. Edward Yourdon. Oh, I said I wouldn't say that. Ed Yourdon is my guest. His book is Time Bomb 2000, and we'll get back to him right after the break. Because of the show I do, which is fully national in every major U.S. city, I get faxes after faxes and email, and these things say "Y2K problem solved, silver bullet," blah blah blah blah. I bet I've packets to have a bullet to fit this thing. What do you say to all that?

[00:26:22] Edward Yourdon:  
Well, the same thing that all the other year 2000 programmers are saying, which is it is never going to happen. Some of these announcements and some very important, some of them are picked up by the media because the media would love to have kind of a Hollywood ending to this story.

[00:26:40] Art Bell:  
Sure.

[00:26:41] Edward Yourdon:  
But it's not going to work primarily because of the variety of computers and programming languages that we're dealing with out there. If it were just COBOL as one programming language and one kind of computer from IBM, then perhaps we could come up with a more or less silver bullet. But there are roughly 500 programming languages and dozens, if not hundreds, of different kinds of computers. Particularly when it comes to these embedded systems. So the sad news is that there is no silver bullet. There are various partial solutions for certain kinds of programs, but that's about the best we're ever going to do.

[00:27:22] Art Bell:  
So when people out there read in newspaper articles that somebody's claimed to have a silver bullet to fix all of Y2K, it's BS.

[00:27:30] Edward Yourdon:  
It's BS. It may be innocent BS or deliberate misleading, but unfortunately, it's BS.

[00:27:37] Art Bell:  
Yeah, I thought so. The most important thing that I and you already mentioned it that I think people want to know now? At least the ones who listen to me and are kind of caught up on what's really going on, virtually, as opposed to what the media is telling the rest of the masses, is how it's going to affect them, and how is it going to affect them? What do you think in reality is going to occur on that? Actually, not on that day. It's going to occur before that day, but on that on the big day, what's going to be happening?

[00:28:13] Edward Yourdon:  
Well, I think it's crucial that everybody realize that it's going to have a different impact on every one of us, depending on where you live in the country, what your health situation is, and you know all the other personal details. But for most everyone, there are three critical things that we depend on. We usually refer to them as the Iron Triangle. In the year 2000, field that's utilities, telecommunications, and banking. If you wake up on New Year's morning and find that the lights are out, the phones are dead, and the banks are closed, then most everything else is going to be pretty secondary. So those are the fundamental three that we're all worried about. Now, for some people, there may be health issues. If the hospitals are closed, if you don't have access to critical pharmaceuticals, that's going to be a real problem. You're going to have different kinds of problems depending on whether you live in Minneapolis or Miami. The temperature is pretty different, and so on. But again, it starts with those critical three.

[00:29:08] Art Bell:  
Let's get them again: lights, in other words, power, banking, and what else?

[00:29:15] Edward Yourdon:  
Phones.

[00:29:16] Art Bell:  
Phones.

[00:29:16] Edward Yourdon:  
Telecommunication.

[00:29:17] Art Bell:  
That's right, phones. All right, one at a time. Power.

[00:29:21] Edward Yourdon:  
Well, the problem with power, and really most everything else, you start looking at, is that we're not talking about just one power company. Where again, you might imagine the Hollywood miracle through you know the combination of genius and extremely hard work and so on. Maybe they'd fix it. In the case of power, we're dealing with roughly 7,300 utility companies in the United States,

[00:29:45] Art Bell:  
Right.

[00:29:46] Edward Yourdon:  
Of which 108 are nuclear power plants, and of which zero, none whatsoever, are year 2000 compliant at the moment.

[00:29:52] Art Bell:  
What? Now, how about the now? Surely you would think the Atomic Energy Commission would have had the nuclear plants definitely Y2K compliant. Well, above and beyond all else.

[00:30:04] Edward Yourdon:  
Nope, nope. When my daughter and I started researching our book, we found that the NRC, the Nuclear Regulatory Commission, had posted an advisory notice up on the internet at the end of '96, saying, you know, of all you nuclear power plants, you might want to be aware. This doesn't constitute regulations or instructions or requirements. That just, you know, we thought you might want to take a look at it. Now they're beginning to tighten up and putting a lot more pressure on the plants. But it appears that they do not have the resources to actually physically examine every single nuclear power plant. Not that they're all that. They're going to do a random sample and audit a couple dozen.

[00:30:39] Art Bell:  
They are very heavily computer dependent, though, aren't they?

[00:30:42] Edward Yourdon:  
Well, all of them are. Yeah the problem with all the power plants is that they've got typically in the range of 10 to 20 thousand so-called embedded systems, little microchips monitoring the both the production and also distribution of power. And within that fairly large number of 10 or 20 thousand, the failure rate is going to be fairly small, probably on the order of 1 or 2 or 3%. The trouble is you don't know which ones are going to fail. So the power plants, on average, have got a task ahead of them that is going to take on the order of two years. And guess what? We don't have that time left anymore. And $20 million or $30 million to track all these things down. And the reason that computer people like me are very worried about all this is because again we're not just talking about one utility company, but 7,300. Statistically, this goes back to some of the data from people like Capers Jones and a couple of others. We know from the last 30 years in the computer field that about 15% of all projects, all software projects, whether it's something going on at Microsoft or anywhere else, 15% of them are going to be late, not just by a day or two, but by an average of six or seven months. So if you take 15% of the power plants, they may still be working on it, you know, come New Year's Eve in 1999.

[00:32:02] Art Bell:  
Right.

[00:32:04] Edward Yourdon:  
Same thing with the banks. There are 11,000 banks in the United States.

[00:32:06] Art Bell:  
Well, before we even leave banks, the big Western power failure. I don't. You just moved to Albu. You're in Albuquerque.

[00:32:15] Edward Yourdon:  
Actually, I'm in Taos.

[00:32:16] Art Bell:  
Taos, oh Taos, even farther removed. Where did you live before Taos?

[00:32:21] Edward Yourdon:  
New York City.

[00:32:22] Art Bell:  
New York City. All right. I assume, and I've heard, the rumor has been that you moved from New York City to Taos because of what you see coming. Is that true?

[00:32:33] Edward Yourdon:  
It's partially true. I've gotten to the point where I don't even go into much detail about my personal plans anymore because there's a tendency, at least in the newspaper media and television reports, to boil it down to black and white sound bites.

[00:32:48] Art Bell:  
I know, I know, but that's not us. We got all the time in the world, Harrison.

[00:32:52] Edward Yourdon:  
Okay. Well, let me give you the relatively short explanation. One of the things that I think you can do at this point is look at year 2000 as an approaching hurricane, the way the North Carolina people did a few days ago, and say, "All right, I see it coming. I better factor this into my plans without panicking." In my case, it turns out that completely aside from year two thousand, the youngest of my three kids is heading off to college this fall.

[00:33:21] Art Bell:  
Right.

[00:33:21] Edward Yourdon:  
My wife and I are now in the empty nest stage of our life, and we had thought probably two or three years from now we'd sell our apartment and you know get a smaller place in New York and spend more time out west, which I love. Because of year 2000, we simply decided to move up the timetable. The real estate market is really great right now, so it just was a good time to do it. Originally, I had thought maybe we'd spend New Year's weekend of 1999 down in Florida, perhaps on the beach. And then I thought, well, maybe I better give it a week, and then maybe a month, and then a couple of months. And then, the more I thought about it, the more I thought I'd better be someplace where I could stay indefinitely, if need be, depending on just how bad things might be. And in a city like New York or Boston or Chicago, I think it could get pretty bad.

[00:34:11] Art Bell:  
Yeah, plus third of the U.S. including Canada and Mexico has gone down now. Actually, but once, particularly, I recall because I was on the air, and ostensibly at the end of the entire investigation, they said that the grid went down because one company in Idaho somewhere, went down and it took everything down like so many dominoes. Now that's one little power company, and I always thought the whole idea of the grid was to isolate an outage and continue to provide service to the rest of the country. And the grid seemed to work in a backwards fashion then. But if 15% of them go down, what chance is there for the grid, even portions of it, to remain up?

[00:35:01] Edward Yourdon:  
Well, we're obviously talking about life and death questions here, and it's one thing to have a casual conversation about it on the air tonight, but that very same question was raised by Senator Robert Bennett in the Senate two months ago.

[00:35:13] Art Bell:  
That's right.

[00:35:14] Edward Yourdon:  
Of the top experts, I mean, I don't spend my career working in the utility industry, but Bennett had raised the same question, and the answer was, we don't know. We don't know. Do not know. They said they think the odds are small, but as you said a moment ago, we have experience, you know, both in the western states. That was the summer of '96 that happened, and also back east in New York and on the East Coast, we've seen cases where big chunks of the grid go down.

[00:35:44] Art Bell:  
Yeah.

[00:35:44] Edward Yourdon:  
We think many of us think it's going to be exacerbated with this year 2000 thing because the utility industry is going through a big deregulation activity right now, which raises the possibility that some of them are going to avoid putting money into year 2000 repairs because they're trying to save money or unload some of their plants or whatever.

[00:36:06] Art Bell:  
Great, great. So you could. So it's we have to inspite. It's entirely possible. On that day, we'll be out of electricity.

[00:36:18] Edward Yourdon:  
I think it's entirely possible, and the real question, of course, which you know our friends in North Carolina are going through right now, is not so much whether we'll have a fatal crisis when the lights go out, but rather how long will it take to get them back on again.

[00:36:33] Art Bell:  
Well, I was about to use that analogy. In other words, this damn hurricane is sitting there like a dummy, just picking up rain and dumping rain on land. It's horrible. Is Y2K going to sit on us like that? Are we going to have like a one or two day, or even a week, or a month worth of problem, or what? Are we? How long is this thing going to circulate over our heads?

[00:36:55] Edward Yourdon:  
Well, again, the honest answer is we don't know, and the best experts in the world don't know, and everybody's got to plan accordingly. The common experience that all of us citizens have is that even if there's a hurricane, the lights are rarely out for more than a couple of days. But the folks up in Montreal can give you some different answers to that because of that ice storm back in January.

[00:37:18] Art Bell:  
Right.

[00:37:19] Edward Yourdon:  
In the suburbs around Montreal, they were without power for a month.

[00:37:22] Art Bell:  
A month.

[00:37:23] Edward Yourdon:  
And that makes it a whole different situation, especially if it's in winter time. Same thing has been happening in Auckland, New Zealand, through a combination back in February, the entire city of Auckland went down in terms of power for a month. Now, a couple days, you know, we can all get through that. That's not a big deal.

[00:37:40] Art Bell:  
Well, actually, it is. It's almost unimaginable. I can't imagine being without power for a month.

[00:37:46] Edward Yourdon:  
Oh no, no, a month is bad. A couple days, I said, you know, if somebody tells you there's a blizzard or a hurricane and the lights might be out for a day or two, you know, you get some candles and some bottled water. I mean, basically, what the folks in North Carolina are doing, and it's unpleasant, and in some rare cases, it might be life threatening. But most everybody gets through it. In fact, as you saw on the TV reports, some people thought it would be a good chance for a party. If it goes on for a month—

[00:38:10] Art Bell:  
Naturally.

[00:38:10] Edward Yourdon:  
It's not a party for anybody.

[00:38:11] Art Bell:  
That's right.

[00:38:12] Edward Yourdon:  
That's pretty obvious.

[00:38:13] Art Bell:  
Yeah.

[00:38:14] Edward Yourdon:  
And beyond a month, well, actually, even beyond a few days, but certainly when it gets to a month, you have some other terrible consequences. Particularly, the second major form of utility, which is water. If you live in a city, you know, you turn on the water faucet, and nice clean water comes out from where? You know, well, from a water purification plant, which is powered by electricity. One of the great advantages I have here in New Mexico is that I've got my own well in my backyard. So, you know, the folks in the cities have the additional risk of water contamination if the power stays out for more than you know a few days at a time.

[00:38:56] Art Bell:  
So, you know, with the power would go the water, and I guess, if the power stayed out, there would be very quickly cascading events in all kinds of arenas. Things that would begin to ground to a halt, and at some point, it in the worst case, the whole thing would feed on itself, wouldn't it? And it would get exponentially worse quickly.

[00:39:25] Edward Yourdon:  
Well, that's I think one of the things that we computer people worry about the most. We have enough trouble tracking down and fixing a computer problem when it involves an isolated failure, and now here, by definition, every single computer that has any date sensitivity to it is going to roll over at the same time, and then all of these problems begin interacting with each other and becoming compounded, so to speak. Again, it's particularly troublesome if we lose electricity for more than a couple of days. The Montreal people found this out. You know, a lot of the hospitals and police stations and so on had diesel generators to keep them going, but they were never intended to be used for more than a few days at a time. At the end of a month, you run out of diesel fuel, you burned out the generators, and you're out of luck at that point. And that seems to be true throughout the country. That the hospitals, schools, emergency operations are pretty well prepared for short-term problems. Everybody expects this hurricane in North Carolina is going to move away, but if it were to sit there for three weeks or so, it'd be pretty hard for anybody to keep going at that point.

[00:40:41] Art Bell:  
It really would, and I if you were to have to make a guess, and that's all it can be right now, based on what you know about the programming, and the power companies, what do you think is going to happen? What do you think? I mean, it's asking for a personal opinion now.

[00:41:01] Edward Yourdon:  
Personal opinion. I believe we're going to have regional blackouts. I mean, I again, I'm not quite as pessimistic, perhaps as Gary North. I don't see the entire country going black, you know, for weeks at a time necessarily, but least a handful of the major cities and other regional areas, including this area, New Mexico, that I live in. Following that, I foresee the possibility of dirty power, for lack of a better phrase, spikes, brownouts, surges, just noise, for possibly several weeks until the entire grid stabilizes.

[00:41:35] Art Bell:  
Well, that's very damaging.

[00:41:36] Edward Yourdon:  
Certainly to electronics. I mean, personal computers, any kind of delicate electronic equipment. And again, Montreal was a good example of that.

[00:41:44] Art Bell:  
Oh, look, I'm three computers down over the last year and a half. Thank you very much.

[00:41:48] Edward Yourdon:  
Power spikes.

[00:41:49] Art Bell:  
Yep. Yep.

[00:41:49] Edward Yourdon:  
So I mean, it's something we've already had experience with. And again, if you have that kind of instability in the power grid of regional blackouts, there's bound to be some aftereffects as things start coming back online again.

[00:42:06] Art Bell:  
It's going to be a big celebration, you know, that night going into January 1st, and big celebration. And it sounds to me like people are going to wake up with more than one headache.

[00:42:18] Edward Yourdon:  
I think there's a good chance. I really do. You may find some of these celebrations getting cancelled as we get closer in and people begin to realize just how bad it can be. But again, if you look at the hurricane in North Carolina, there are people having parties even as we speak, while I think the more prudent people are boarding up their windows and trying to get out of town.

[00:42:36] Art Bell:  
Well, that's correct, and you're right about the partiers. And in a very imperfect world, which it'll be on that day, possibly they'll be, you know, they won't last real long. Those people will be probably the first to go.

[00:42:54] Edward Yourdon:  
Quite possibly, certainly.

[00:42:55] Art Bell:  
Yeah. I guess at least they can take a personal position that they partied right to the end.

[00:43:03] Edward Yourdon:  
Yeah, they may watch the ball drop in Times Square and then watch all the lights go out, and then after that, it may not be quite as much fun anymore.

[00:43:09] Art Bell:  
You know what I tell people? I tell them, hey, you want to know what it's going to be like? Go out to front of your house to where the big breaker box is, wherever your big breaker box is, and just throw your mains off, and then go back in the house and walk around for a while, and then you'll know how much you're going to. I mean, there are a lot of places where people take electricity utterly for granted. Period.

[00:43:34] Edward Yourdon:  
Well, certainly in the major cities across the country and throughout you know Western civilization, yeah. I mean, it has. Well, actually, one of the interesting things about this for America is that we've got reliable infrastructures that we've always taken for granted. You pick up the phone, you always get a dial tone. You turn on the light switch, you always get the lights on.

[00:43:53] Art Bell:  
Yeah.

[00:43:54] Edward Yourdon:  
You turn on the water faucet, you always get clean water coming out. Certainly throughout my lifetime, that's been the case.

[00:44:00] Art Bell:  
Well, in that case, then people should remember these days now fondly, shouldn't they? All right, we're at the top of the hour. Hold on, Ed. You've got a good break here. We'll be right back. Ed Yourdon is my guest, a logical follow on to Gary North. I'm Art Bell. This is Coast to Coast AM.

[00:44:16] Art Bell:  
Ed, I'm considering changing my career to the computer networking field. In light of your appearance and the whole Y2K thing, would you please comment on the type of job skills that might be useful after Y2K? And I was tempted to say something like perhaps stonemason.

[00:44:47] Edward Yourdon:  
Well, it's going to depend a lot on how serious this Y2K problem turns out to be. If it's only moderate, there's going to continue to be an enormous demand for software people to fix all the things that didn't get finished in time, or to fix all the bugs that we weren't aware of, and even without Y2K, there was already a shortage of about 300,000 programmers in this country because it's just it's a booming industry, and because of all the resources that have to be applied to year 2000, an awful lot of work that would otherwise be done, new computer systems and so on, have been put on the back burner. So that if we manage to get through all of this, which obviously all of us hope will be the case, it's going to be a terrific career. On the other hand, if everything does fall apart and the worst scenario develops, you might even see a Luddite reaction where all the programmers are hung from the nearest tree, and then as you say,

[00:45:45] Art Bell:  
Well-

[00:45:46] Edward Yourdon:  
Perhaps it would be better to become a farmer or a stonemason or-

[00:45:48] Art Bell:  
Stonemason, right.

[00:45:49] Edward Yourdon:  
Something along those lines.

[00:45:51] Art Bell:  
Well, by the way, that's really a good question. If things go really wrong, which you seem to be leaning toward, and Gary certainly does, would there be could there be really a witch hunt like that? Such a terrible reaction against computer programmers.

[00:46:12] Edward Yourdon:  
I frankly really doubt it. It's more likely that you're going to see the witch hunt taking place between the politicians and business leaders and so on, who are going to be busily blaming each other for having allowed this to happen. But it is something that we computer people occasionally joke about, that if it's really bad, you might not want to admit what career you've been in for the last 10 or 20 years.

[00:46:39] Art Bell:  
God. All right, let's talk about banking for a second. Now, money makes the world go round is the old saying, and if money makes the world go round, there's no money does the world stop going around? I mean, what's going to happen with banking?

[00:46:55] Edward Yourdon:  
Well, I think there's a fairly good consensus that if anybody does make it, if any industry sector makes it, it'll be the banks and financial institutions. They're at the front of the list, and at the back of the list are state and local governments and hospitals and so on. But in terms of banking, there are roughly 11,000 banks in the United that are under enormous pressure, both self-imposed and even more importantly imposed by the Federal Reserve System, to get everything finished by the end of this year.

[00:47:27] Art Bell:  
So the Fed is at least doing the right thing?

[00:47:31] Edward Yourdon:  
As best they can, as best they can. I mean, there's a shortage of properly trained inspectors and auditors, and one could argue that they should have gotten all of this started two or three years earlier. But you know that's all water under the bridge. They are working on it. You know the banks have got the money, they've got the people, they've got the sense of urgency. That doesn't necessarily guarantee that they're going to finish. And again, one of the things that I worry about as a not only a computer programmer but also a software engineering consultant is we're not really very good at large complex projects. Whether it's the Denver International Airport, they've got such a lot of bad press, or Microsoft being a couple of years late with any one of its products, I mean we just don't do very well on big projects. And so when you hear that the Bank of America, for example, just to pick one random example, has got 1,000 programmers working on their year 2000 project,

[00:48:29] Art Bell:  
Wow.

[00:48:30] Edward Yourdon:  
That sends shivers up and down my spine. I mean, I very much hope they make it. But you know, the conventional wisdom is that if anyone's going to make it, it'll be the big banks, and if anyone's going to be in trouble, it'll be the little banks. Well, that may be true, but there's some big money involved here. Citibank is spending $650 million. Most of the you know the major U.S. banks are spending hundreds of millions of dollars, and you have to cross your fingers and hope that they'll do it. Now, the biggest risk I think that they all run is not necessarily within their own computer systems, but rather their connections to everything else. They're just as vulnerable to the lights going out as everyone else is.

[00:49:15] Art Bell:  
Yeah.

[00:49:16] Edward Yourdon:  
And where was it in the New York Times last October? There was a report from Chase Manhattan Bank as just a typical example of a big American bank. They identified and all of their external interfaces, computerized interfaces with other banks and the government agencies and so on. 2,950. Now these are external organizations or external computer systems over which they really have very little control. What they have to do, and what every American business is now doing, is you go out to your suppliers, your vendors, your customers, and you think about that in terms of a bank. If your biggest customers go bankrupt, what's it going to help you if you fix all your computer systems? You're still dead in the water.

[00:50:02] Art Bell:  
You'll be waiting for somebody to make a deposit who is not going to be making it.

[00:50:06] Edward Yourdon:  
That's right. So, in fact, the biggest problem with all of this stuff is our growing awareness of exactly how interdependent we are. Most of the banks are finding that they've got several thousand vendors and suppliers and so on to deal with. They're not going to be able to operate if the phone lines are down or the lights are out. So again, the good news is that if anybody's going to make it in terms of getting their own house in order, it probably will be the banks. The bad news is that they are not completely in control of their own destiny. And of course, the serious thing for them is that, in the literal sense of the word, they're running a con game. Confidence. If we lose confidence, the game is over.

[00:50:48] Art Bell:  
All right. Let me stop you.

[00:50:50] Edward Yourdon:  
In anticipation of that, by the way, yeah. America, Australia, and New Zealand are the first three thus far whose governments have already announced that they're printing extra currency in case of bank runs next year.

[00:51:03] Art Bell:  
Exactly where I was going. We're printing what a couple hundred billion dollars or something in currency.

[00:51:10] Edward Yourdon:  
We are, according to the Fed, raising the amount of cash that will be available from $150 billion to $200 billion.

[00:51:17] Art Bell:  
So it's an additional $50 billion.

[00:51:19] Edward Yourdon:  
Apparently, that's going to be printed.

[00:51:22] Art Bell:  
That means that they anticipate the possibility, and we're way off on sensitive ground here. I know they anticipate the possibility, obviously, of bank runs.

[00:51:35] Edward Yourdon:  
One would imagine so. One also has to wonder why have they announced it now in August of 1998, 16 months before the big day? You can either take an optimistic or pessimistic outlook on this and say, well, maybe they're trying to persuade people early that there's no need to fear because they're printing all this money. Of course, if you do the arithmetic, and this is where an economist like Gary North is really in his home turf,

[00:52:01] Art Bell:  
Yes.

[00:52:02] Edward Yourdon:  
Do the arithmetic and you find out that that doesn't go very far if you divide that extra $50 billion amongst 260 million Americans.

[00:52:11] Art Bell:  
That's right.

[00:52:11] Edward Yourdon:  
If everybody tries to take out even a month's worth of cash, we run out.

[00:52:17] Art Bell:  
Yeah, I know. And I want to. We all have to be very careful here because I don't want to add. I really don't want to add to the possibility of you panic and bank runs and do what Y2K wouldn't do by causing a panic. So.

[00:52:38] Edward Yourdon:  
Well, I would argue though that if that was going to happen, it would have happened already. If you take a look, very sober articles and speeches and statements from everybody from Clinton and the British Prime Minister to Alan Greenspan to articles in Business Week and the New York Times. I mean, if people looked at all of that and were in the mood to take it seriously and panic, they would have done so already.

[00:53:00] Art Bell:  
Well, I'm going to argue with you there. Look, I can have the most important guest in the world coming on, and I can promo that tonight. You know, next week, so-and-so is going to be on. Should be tremendously exciting, but because it's next week, people just go okay, and you know they get very excited the day before the appearance of some magnificent guest. But a week beforehand, hell, they don't even think about it.

[00:53:25] Edward Yourdon:  
Well, I guess that's my point. That we could be saying almost anything and making predictions about bank runs today, and no one's going to pay attention because that's next year.

[00:53:34] Art Bell:  
Yep.

[00:53:34] Edward Yourdon:  
And particularly next year, when we hit not only the April 1st date that I mentioned, but a few others like July 1st, when 46 more states begin their fiscal year, that's when we move from subjective speculative opinion about what might or might not be going on with the banks

[00:53:50] Art Bell:  
To reality.

[00:53:51] Edward Yourdon:  
To reality. Now, if it turns out that half the states collapse and cannot send out monthly pension checks, then there is a risk, obviously, which none of us want to contribute to. But I don't think we're going to be a factor at that point. If people are convinced, as say the Russian citizens seem to be today, that things are not going well, they're going to be down at the bank trying to get their money out.

[00:54:18] Art Bell:  
Well, all right. Let's approach it this way. What have you done? Without giving me specifics, what have you personally done to prepare? Have you taken- I'm- Boy, I don't know how you even ask this. Have you taken steps to personally prepare financially?

[00:54:46] Edward Yourdon:  
I've taken some. I'm still up in the air about some others because the options are not easy and obvious.

[00:54:54] Art Bell:  
Yeah.

[00:54:55] Edward Yourdon:  
I mean, I'll tell you the simple, obvious thing that I have done, which is simply to get out of the stock market.

[00:55:02] Art Bell:  
Uh-huh.

[00:55:02] Edward Yourdon:  
Which, again, like some of the other decisions I've made and other people are making, are driven not entirely by year 2000. The stock market's crazy enough anyway, and you look at it and think, well, Y2K or the Asian crisis or any number of other things could turn out to be the straw that breaks the camel's back. So I'm out of the stock market, out of mutual funds. I'm you know everything's in the money market account. That was easy. I mean that was a no-brainer. The hard part, which I have not decided to do, is how to deal with my retirement funds. If you try to take money out of your IRA or Keogh or 401(k), you get penalties.

[00:55:42] Art Bell:  
You betcha.

[00:55:42] Edward Yourdon:  
Yeah. In fact, I mean, I have it easy because I'm a self-employed consultant. I can do whatever I want, except for the penalties. But if you're an employee with a 401(k) plan, you can't get your money unless you quit.

[00:55:54] Art Bell:  
That's right.

[00:55:55] Edward Yourdon:  
So you know that's not a trivial decision. And I guess all I can say there is that whatever decisions I really want to make in that area, I'm going to try to do by the end of this year because I think I'll still have all my options available to me.

[00:56:11] Art Bell:  
Hey, well, you know, people can take their cue from that. Fine, thank you. But what about, you know, I joked earlier about the credit card companies. What about credit card companies and credit? And do you advise people to be out of debt, or will it make any difference? In other words, if things begin to collapse, how are they going to collect a mortgage from you?

[00:56:34] Edward Yourdon:  
Well, you realize that you're now asking economic questions of a computer geek. But as just you know, an ordinary intelligent person, I've looked at this whole thing and I've said, well, the first piece of common sense is don't put all your eggs in one basket. Don't bet the farm on any one particular scenario because there are so many unknowns. And the second thing that occurred to me was simply that in the face of uncertainty, I'd like to be as liquid and as flexible and as unconstrained as possible, so you know lots of debt and so on. I mean, you can certainly imagine some scenarios where you might actually do very well by virtue of having a lot of debt, hyperinflation and so on. But from my perspective, I want to have as many options open and avoid as many serious risks. You know, if I end up being unemployed and we have a serious deflation and I'm sitting on a big mortgage, that doesn't sound like a very good scenario to me.

[00:57:31] Art Bell:  
No, nor to me. I've got to be so careful in this area because I really don't want to contribute to a problem that I see coming. When do you think? Here's a good question for you. When do you think it's possible that the American people, in fact, the world's people, will suddenly be what they aren't right now, and that is suddenly aware that hey, this is real? When will that dawn on them? When will the light bulb go on? Because that'll be an important moment.

[00:58:04] Edward Yourdon:  
Well, that's an area of enormous concern for all of us working in this area because we're afraid that it may flip overnight from today's version of total denial or obliviousness to a reaction of complete panic, and that's obviously the worst of all scenarios. I think that there's going to be a steadily rising level of awareness, but there won't be a connection to action for quite a while. Everybody's heard about year 2000 one way or another, but it just sort of goes into the general category of bad things that might happen sometime in the future. My biggest concern is that unless the government takes a very strong, active leadership role, as they are, for example, in Australia and England with television ads and the whole works, unless our government does that, it may be this April 1st scenario we were talking about, where we wake up in the state of New York and find that the government of New York is unable to pay any of its bills. That'll get on the television. That might do it.

[00:59:09] Art Bell:  
That might do it. Yeah, New York.

[00:59:11] Edward Yourdon:  
Well, New York State and Japan and Canada all on the same day, but see that's a terrible way to suddenly make the American public take this seriously. I think it's very discouraging. For example, that the President Clinton gave a fairly serious speech about year 2000 on July 14th. It wasn't even televised.

[00:59:32] Art Bell:  
I know.

[00:59:34] Edward Yourdon:  
I mean, the text is available, and I had some criticisms about some of the things he said, but at least there was some public statement from the country's leader that could have been, I think, given a lot more publicity.

[00:59:48] Art Bell:  
Well, you know, everybody's worried about Monica, and so not paying attention. On Ed, we'll be right back. Ed Yourdon is my guest. His book, current book, is Time Bomb 2000. You're going to want to read it.

[00:59:59] Art Bell:  
Counterpart to Gary North. Ed is the computer guy, the technical guy. Gary is the economic guy. Ed Yourdon will be right back. Are you thinking in your category of expertise? Says, would it be possible for a company like Microsoft that has a programming team in place capable of writing complex programs with over 25 million lines of code, could they come up with a silver bullet?

[01:01:11] Edward Yourdon:  
Well, you know the common rumor is that Bill Gates has already done it. He's got the solution in a vault somewhere, waiting to unveil it sometime next year. Now the answer is no. Unfortunately, first of all, you have to remember that the attempts that Microsoft has made develop 25 million lines of code have been as late and as screwed up as everybody else's. They're not perfect. They happen to be among the richest and most powerful. They've got enough work just to get their own house in order, which they're late on arriving at because, like everybody else, they didn't really take it seriously for quite a while. Yeah, they're going to have enough trouble just getting their own house in order, and they certainly don't have much to offer the rest of the world. I mean, they could conceivably come out and help people get their PCs fixed if they were interested in doing so, but they have no particular expertise in the area of mainframes or embedded systems, and that's certainly where a big part of the problem is going to be.

[01:02:15] Art Bell:  
Do the mainframes run? Give people a sense. I mean, what do the mainframes and these embedded chips in systems? What do they run typically? What do they do? Power companies, yeah.

[01:02:27] Edward Yourdon:  
Well, the mainframes are in the large Fortune 500 kinds of organizations: the banks, the insurance companies, the government agencies, and the power companies. You know, the local power company that has to print a million bills a month is going to have a big fat mainframe. So it's the phone company. So those are the ones that are dealing with the that have the oldest software because they've been printing phone bills for the last 30 or 40 years, as opposed to Silicon Valley. They've got a whole lot of sexy stuff, but they've only been around for two or three years.

[01:03:03] Art Bell:  
If Ed's projections are correct, this calls for a social comment which you don't have to make. What's your best guess where this event will find its place in human history?

[01:03:13] Edward Yourdon:  
Well, I hope that it's no worse than the Great Depression. Frankly, if you listen to the worst kinds of scenarios from the Gary North, it could be like the Black Plague. You know, civilization continued on, but it was a pretty bad period of time.

[01:03:31] Art Bell:  
Right. Mad Max scenario.

[01:03:33] Edward Yourdon:  
Actually, what we're going to have is absolute chaos for no more than a couple of days, maybe a week.

[01:03:41] Art Bell:  
Yes.

[01:03:41] Edward Yourdon:  
And that unfortunately represents optimism when compared to Gary North, I'm hoping that will be followed by no more than a couple of months of moderate chaos, where we'll have something more equivalent to a third world economy, where the phones work sometimes but not always, the lights work sometimes but not always, until things really stabilize. But if we have those two things to begin with, then I don't see how we can possibly avoid a major league recession, if not depression, and that's what people are predicting in a variety of different forms. Gary North's scenario is kind of the you know the worst end of the scale. But people like Dr. Edward Yardeni, the chief economist at Deutsche Morgan Grenfell, is also predicting a 70% chance of a national recession, a global recession, actually.

[01:04:32] Art Bell:  
God. All right. I guess we, in a way, this is the right time for this question. Please ask Ed if everything goes down, January 1, 2000. Worst happens. Due to the problem not being fixed, and you say it can't be fixed in time, and then finally, some at some later date, they fix it six months, a year later. Can everything start back up again and business run as it once was, or is there some possibility it virtually will simply stay down? I don't want to say forever, but good portion of our adult lifetimes, how about that?

[01:05:18] Edward Yourdon:  
Well, I think we're completely in the range of speculation there, but it depends, I think, on just how long a period and how pervasive a form of disruption we have. You know, when I've said that it cannot be fixed in time at this point, I want people to realize that we're not really talking about an all or nothing proposition. We will manage to get probably 75% of the computers in this country fixed. You know, it's a question of whether the glass is half full or half empty, and it's a question of whether we get 75% or 80% or 90%, because that'll have a lot of impact in terms of this question you've just raised. If we manage to get all but 10% of the utilities fixed and running, and all but 10% of the banks, et cetera, then I would imagine a period of chaos, followed eventually by return to normal. With as I was saying earlier, nothing worse than a great depression. If we only get 75%, or 60%, or 50% of the banks and the utility companies and the phone companies repaired, there is clearly some risk that we might not get back, you know, for the rest of our lifetime. I mean, I'm hoping very much that that won't be the case, but there's no way that I can prove it one way or the other.

[01:06:37] Art Bell:  
All right, I just heard an ad. Maybe even I ran it. I don't know. They said 30 million people will join the internet this year. The internet is a really really important to me arm of telecommunications. What is likely to occur to the internet?

[01:06:56] Edward Yourdon:  
Well, one of the ironies about the internet is that it was designed, as you may know, to withstand nuclear attack. The internet used to be ARPANET. It was the brainchild of the Defense Department of a communications approach that would manage to reroute messages around any local outages.

[01:07:15] Art Bell:  
Right.

[01:07:15] Edward Yourdon:  
Which is great. Now the problem, though, is that it's grown far beyond what the military originally thought of it as.

[01:07:22] Art Bell:  
Sure.

[01:07:22] Edward Yourdon:  
And the internet is vulnerable on about four different levels. First of all, if you don't have dial tone, you don't get on the internet, right? At least I don't. I don't know about you.

[01:07:31] Art Bell:  
That's right. There are a few people out there who manage to get in by microwave shots, but they are a teeny weeny minority.

[01:07:38] Edward Yourdon:  
Right. So the basic phone system is a big part of the equation. Second problem is that the internet is serviced, so to speak, by a vast collection of servers and routers and gateways and hubs and switches and all kinds of things that, in many cases, are running on old equipment. You know, your internet file server is often a leftover 386 or some other kind of hand-me-down machine that's sitting in the closet.

[01:08:07] Art Bell:  
Yep.

[01:08:07] Edward Yourdon:  
The hardware and the network operating systems and a lot of the basic software has got problems that nobody is paying much attention to because the internet community is, in my opinion, kind of intellectually arrogant and they believe that none of this applies to them. The third problem is that even with the newest sexiest stuff, Java, there's nothing to prevent you from having year 2000 problems. The internet log routine on my website is non-compliant.

[01:08:38] Art Bell:  
On your website?

[01:08:40] Edward Yourdon:  
Well, because I'm using standard software from an internet service provider and they provide a standard utility that I can use to find out how many hits I have on my website, and that's

[01:08:50] Art Bell:  
Right.

[01:08:50] Edward Yourdon:  
That has a year 2000 problem in it.

[01:08:52] Art Bell:  
So what's going to happen to your website?

[01:08:54] Edward Yourdon:  
Well, it I mean, assuming that nothing else goes wrong, it just means that all the little reports I print out about how many people come to visit my site may be scrambled up. The last thing to keep in mind,

[01:09:05] Art Bell:  
If anybody's coming to visit at all.

[01:09:07] Edward Yourdon:  
Yeah, if anyone's coming at all. The last thing to keep in mind is that the primary justification or use of the internet for a lot of the big businesses these days is to support e-commerce.

[01:09:18] Art Bell:  
Sure.

[01:09:19] Edward Yourdon:  
Which means that they want customers like you and me to dial up on the internet and access. It turns out their back end mainframe

[01:09:27] Art Bell:  
Computers.

[01:09:28] Edward Yourdon:  
Right. You can order something over the internet and you're dealing with a web browser and all this really new technology, but at the end of the chain, you're hooked into the company's mainframe production database.

[01:09:42] Art Bell:  
Absolutely.

[01:09:43] Edward Yourdon:  
So that if that goes down, I mean, we, you, and I might still be able to send email to one another, but the commercial aspect of it is very vulnerable to the old legacy mainframe systems.

[01:09:53] Art Bell:  
No, because I couldn't buy anything.

[01:09:58] Edward Yourdon:  
Right.

[01:09:58] Art Bell:  
For example, my wife has learned the art of getting cheaper airplane tickets by ordering them through the internet.

[01:10:05] Edward Yourdon:  
Right.

[01:10:05] Art Bell:  
It's a great way to do it. That's the kind of thing that would suddenly be non-functional.

[01:10:11] Edward Yourdon:  
Yeah, I mean, assuming the phone lines are still up, and assuming that you know we didn't have these other problems, in order for your wife to be able to buy a plane ticket, she's interacting with the American Airlines Sabre system or whichever one it is, and that's 30-year-old mainframe legacy software, right? Front-ended by all of this new internet stuff.

[01:10:29] Art Bell:  
Right, the phone system itself. We haven't, we've just barely touched that one. You're right. I mean, everybody in America, especially in America, you go to foreign countries and sometimes you don't get a dial tone, but here, you always get a dial tone. Phones work. I mean, even sometimes when power's out and other things go wrong, phones work. And so, what's liable to occur with the phone system? What do you see technically occurring there?

[01:10:59] Edward Yourdon:  
Well, as with everything else, it's the complexity and diversity that's part of the problem here. You know, when you think phone system, you may think first and foremost AT&T or the you know the Baby Bells,

[01:11:10] Art Bell:  
Right?

[01:11:10] Edward Yourdon:  
But in fact, there are you know a couple of dozen of the major telecommunication firms that probably represent, in fact, I read this somewhere, on the order of 98% of all the phone traffic. Each of those companies, MCI, Sprint, AT&T, and so on, have got massive. In case of AT&T, I think it's a $500 million project to get their systems, their switches, their software ready. And again, we have a pretty miserable track record of accomplishing those sorts of things on time. But I think we're going to probably make it in terms of the big telecom companies in this country. I we're still vulnerable to small telecom companies. You know, the mom and pop phone company in East Oshkosh inject a non-compliant or corrupt data into the system. Again, that's an area where we simply don't know enough about what will happen and what might not happen. But you know, the biggest problem there is probably going to turn out to be not in the major telecom companies, but rather in small businesses. If you've got a, for example, in your radio station, a PBX switchboard that you bought from some reputable vendor three or four years ago, it's probably non-compliant. 90% of the ones built before 1996 are non-compliant.

[01:12:32] Art Bell:  
God, I just thought of that. I do the show from my home, so I don't have a radio station. I'm just on radio station. But you know what? I've got an automatic phone system here that is computer operated. That just to me, and if that, if the computer didn't work, you and I wouldn't be talking right now.

[01:12:50] Edward Yourdon:  
That's right. You know, and what we're most worried about is the small businesses across the country that have 30, 50, 100 people or whatever. And so, the big enough so that they've bought one of these PBX boxes from Lucent or from Nortel or from you know perfectly reputable vendors that they bought three or four years ago. It doesn't occur to them that there might be some problems. And even if you tell them, they don't have the money available right now to just casually go out and spend another $50,000. So that may turn out to be where you know the biggest problems are. Also going to have problems with international calls. If you want to call to South America or Africa, you're not going to have much of a chance of doing that for the first couple days or weeks or months of 2000.

[01:13:32] Art Bell:  
Yeah, that's you keep going exactly where I was going to go. I mean, the phone system is really international, and I remember the Galaxy satellite that went down a few months ago. We couldn't draw money out of our automatic teller machine here in Pahrump. It was down when the Galaxy satellite went down. All the pagers went down. Doctors weren't blah blah blah. It was just a little teeny weeny taste of what could occur in telecommunications, huh?

[01:14:03] Edward Yourdon:  
One satellite.

[01:14:04] Art Bell:  
One.

[01:14:05] Edward Yourdon:  
And by the way, that one was particularly interesting because it was a hardware problem. The main computer in the satellite went down, and there was backup computer that should have taken over, and it didn't.

[01:14:18] Art Bell:  
It didn't.

[01:14:19] Edward Yourdon:  
Right. So you know, this gets back to the point that I was making before, that a lot of the systems that we have throughout this infrastructure have got some degree of redundancy and backup already built in, but they're not really prepared for serious problems. In this case, one satellite goes down, and look what it did. If you imagine all the satellites going down, or some large number of parts of the infrastructure going down, it's very scary.

[01:14:44] Art Bell:  
And that could happen.

[01:14:45] Edward Yourdon:  
I think so. Unfortunately.

[01:14:46] Art Bell:  
All right. Well, for example, the program that you and I are doing right now. Let me see. One, two, three. There are three satellites involved in a chain, in getting our voices to radios across America and beyond, the three satellites and some landline connections. So give it to me straight here, as a broadcaster. How much chance is there that on January 1st, I'm going to be on the air?

[01:15:20] Edward Yourdon:  
I plan on taking a month's vacation. Seriously.

[01:15:24] Art Bell:  
Are you serious?

[01:15:25] Edward Yourdon:  
I mean, actually, this is very serious. I mean, you look at this situation and you think, well, if I'm lucky, it's only going to be messed up for a couple of days. But you know, it could be a month.

[01:15:38] Art Bell:  
Yeah, it could even be a year. I mean, there's only two ways. This signal has to go from here to Oregon, Oregon back to New Jersey, New Jersey up to what they call Big Bird, and then down to radio stations, which wouldn't be broadcasting without electricity anyway. But-

[01:15:51] Edward Yourdon:  
Right.

[01:15:51] Art Bell:  
But so your answer to me as a broadcaster is, plan a vacation?

[01:15:56] Edward Yourdon:  
Yeah. I mean, I think that this is a prudent form of insurance. There's no guarantee that any of this is absolutely going to go wrong, but I think there's enough of a chance that you know this is the equivalent of putting on seatbelts and getting airbags and making sure that your insurance policy is paid and up to date.

[01:16:19] Art Bell:  
By the way, you know what the backup is for me getting my signal to the uplink point, New Jersey.

[01:16:25] Edward Yourdon:  
What's that?

[01:16:27] Art Bell:  
The phone system.

[01:16:28] Edward Yourdon:  
Okay.

[01:16:30] Art Bell:  
I had a young man call me, and this is probably again a kind of away from your field of expertise a couple of nights ago, and he's blind, not sighted, and he's scared to death. Now that brings up the whole specter of people who are disabled, people who are blind or cannot hear, or you know, there's a whole spectrum of people medically dependent out there. What about them?

[01:17:09] Edward Yourdon:  
Let's see. Where did I hear the number about hospitals? Senator Robert Bennett had a hearing on the medical and health industry on July 23rd, I believe there are 8,000 hospitals in this country. The hospitals, unfortunately, have been just about at the end of the list in terms of industries working on this problem. Your typical hospital has got three or four thousand different kinds of medical electronics devices that they've got to check out, plus all the other kinds of computer systems for billing and Medicare and so on.

[01:17:41] Art Bell:  
I mean, is it possible that X-ray machines, that CAT scan machines, that you know, I could go on with that forever? That these machines might not work.

[01:17:51] Edward Yourdon:  
Absolutely, and the scary part is that they are so complex that the hospitals themselves usually don't have the expertise to check them out and decide determine whether they're going to work or not. They've got the same problem I was mentioning earlier with the banks. They are suddenly realizing that they are not in control of their own destiny. They've got to essentially write letters to the X-ray vendor and the CAT scan vendor and the pacemaker vendor and all these companies to say, "Is this device of yours going to work? Will you guarantee it? And if it's not going to work, when are you going to have a replacement or upgrade ready for us?"

[01:18:29] Art Bell:  
Well, I wonder.

[01:18:29] Edward Yourdon:  
The only thing is that they're finding that they're being stonewalled by a good percentage.

[01:18:34] Art Bell:  
I was about to say, I wonder if they're getting letters back. I wrote to my bank. You know, after I did this, Gary scared the hell out of me. So I wrote to my bank, and I got a letter back, very nice letter, and essentially it said we are surely aware of the problem. We have a task force working on it, and we have every confidence that we will be compliant by January first. Or actually, they gave some other date prior to that. But basically, I regarded that letter as a bunch of crap. It didn't tell me anything for sure. It said we're aware of the problem and we're working on it. Thank you very much. We enjoy you as a customer. I think they added.

[01:19:17] Edward Yourdon:  
It's pretty scary, isn't it? Now this is what's going on all across the land right now. General Motors has 100,000 suppliers, and they've sent a similar letter out, and only half of their suppliers have even and of the ones who did, something like 25% provided totally unacceptable answers along the lines of what you said. Don't worry, be happy. We're thinking about it.

[01:19:40] Art Bell:  
Oh yeah. By the way, are cars going to start?

[01:19:45] Edward Yourdon:  
Well, I'll give you the direct answer to that as best I know, but that really is not the right question.

[01:19:51] Art Bell:  
All right. Well, then hold on because I love just hanging people up while I'm still broadcasting here. So we're at the top of the hour. We'll address that one when we get back. Ed Yourdon is my guest. It should be obvious to you what we're discussing. And after a couple of more questions, the cars, you know, I want to ask about cars. And then I want to ask about the fourth major category: power, banking, phones. But there is another. Can you imagine what that might be? Well, I'll be asking about it when we get back. And then we're going to get on the phone lines and let you ask Ed questions. Tell me, are you beginning to be a believer?

[01:20:40] Art Bell:  
This is Coast to Coast AM from the Kingdom of Nye. I'm going to change the order of things. Sure, but that's real selfish on my part. Ed, I asked you a question about cars before the break, and I guess I asked the wrong question. I said, "Will our cars start?" And so I'll ask it again and be wrong again. Will our cars start on January 1st?

[01:21:12] Edward Yourdon:  
Well, the simple answer is probably yes. But I want you to think about several other things because you face the same issue with cars as you do with any other appliance or device or product or service. The first question you need to think about is who should such a question be aimed at? Not me. I'm not going to be around on January 1st if the answer I give you turns out to be wrong. And if you think about it, there are let's say 10 or 20 different automobile companies, each of whom has 10 or 20 models, which they've been producing for 10 or 20 years.

[01:21:49] Art Bell:  
Right.

[01:21:49] Edward Yourdon:  
Add all that up, you've got somewhere between 1,000 and 8,000 different specific combinations of makes and models and years.

[01:21:56] Art Bell:  
Right.

[01:21:56] Edward Yourdon:  
So, for any one person to say with one sweeping answer, yes, all 8,000 different kinds of cars on the road are going to work, you either got to be very very smart or pretty glib. So the serious point here is that's a question that ought to be aimed at your auto company, not at a guy who happens to have read a book, written a book, and you all you want to get it in writing. You don't want it from your salesman. You want it from a vice president or officer of the company. Then you want to think about what kind of a priori assumptions you're going to make about the truthfulness of the answer you get. Another very interesting thing about American culture is that we automatically assume that people are innocent until proven guilty.

[01:22:36] Art Bell:  
Yeah, I know.

[01:22:37] Edward Yourdon:  
And maybe we're going to have to rethink that assumption for year 2000. You know, frankly, you probably don't want to trust the car salesman because he's got a vested interest in giving you the answer that you want to hear.

[01:22:49] Art Bell:  
I don't even trust him when I'm buying a car.

[01:22:53] Edward Yourdon:  
The third question you want to ask yourself is what are the consequences of that answer that you've gotten being wrong? Now, I would say that your car is probably going to be okay, but I don't think you really want to be driving down the highway at 60 miles an hour at midnight because it's a form of Russian roulette that there's just no need to expose yourself that leads to the last question you want to think about, not only with cars but everything else, and that is how do you protect yourself? That is how do you minimize the chances of being harmed by getting the wrong answer? And I'll tell you how I did it. Very simple. I just got a new car a few months ago, a nice new 1998 Jeep. Probably going to work, but rather than buying it, I leased it, and I got it on a two-year lease that expires in February of 2000. Okay, so January 1st of 2000, I'm certainly not going to be out on the road midnight of New Year's Eve, but on the next morning, I'm going to go out and turn on the ignition, and I assume I've got a 99.9% chance that everything is going to be fine. But if it isn't, then I'm not going to be terribly worried. I'll pick up the phone if the phones work, and I'll call the car dealer and I'll say you've got a dead car in my garage, in my driveway. Come take it away. And if they say no, no, no, it's your car, I'll say well maybe for another two months we can argue about those last two months of lease payments, but after that is your car once again. And I made that decision deliberately because I figured I wasn't going to get a straight answer. I wouldn't trust the answer anyway, and I didn't want to be exposed to the possible liability of spending $20,000 or $30,000 of my own hard cash to buy a product that might not work. So I think those are the things you want to think about whether it's a coffee maker or a car or a TV. I mean, all you really want to know is this: is it going to work? If it doesn't work, can I bring it back and I get a refund or a replacement or whatever. But do you trust the answer you're going to get? And in many cases, actually, many cases today, you won't get any answer to your questions as you learn from your bank.

[01:24:56] Art Bell:  
Yeah, nothing that you can trust, right? You know, I read this commercial from North American Trading, it's one of my sponsors, and they refer here to the speech by Senator Robert Bennett. You talked about that earlier. And the commercial begins. Can you imagine getting up in the morning, find that your electricity, water, phone, television, and radios don't work? You may your car may not start. Public transportation not running. Banks, post offices, most public and private offices closed. Credit cards and checks not accepted. Is all of that, as Bennett said in this speech, is all of that possible?

[01:25:33] Edward Yourdon:  
Yeah, I think the odds of all of those things simultaneously failing is probably fairly low. But the odds of having at least some disruptions in some subset of those infrastructure services, I think, I mean, it's high enough that as a prudent adult, I figure I want to have some insurance.

[01:25:53] Art Bell:  
I hear that. All right. Well, let's say your Jeep starts up just fine.

[01:25:57] Edward Yourdon:  
Yep.

[01:25:57] Art Bell:  
Which probably will. The next question is, where are you going to get the gas?

[01:26:04] Edward Yourdon:  
Good question. Yeah. If the fuel distribution services are disrupted, the gasoline trucks or the pipelines or the oil tankers, which are non-compliant, or the oil fields in Texas or Saudi Arabia aren't working.

[01:26:19] Art Bell:  
So it's a long chain.

[01:26:20] Edward Yourdon:  
Yeah, well that's the problem with year 2000. It's like an onion; you keep peeling off a layer, and there's another layer below it. So the odds of it all working smoothly and reliably, as we now take for granted, I don't think it's very high. We actually got every single one of those steps in the chain, so to speak, has got to make sure that its computer systems are repaired and tested and working properly.

[01:26:48] Art Bell:  
Even here's another tough one. Even if we get our act together almost completely, which you now say is impossible anyway, the rest of the world lags. I am told it is rumored far, far behind. Now, our banking system, our telecommunications system, is not just national by a whole long shot anymore. It's international. So, even if we got our own act together, which say we can't, what would the effect from the rest of the world be on us?

[01:27:23] Edward Yourdon:  
It's obviously going to vary from country to country and industry to industry. But here are some scary things to keep in mind. England, Canada, and Australia, and a couple of other countries are doing fairly well. But generally speaking, Europe is about a year behind us.

[01:27:38] Art Bell:  
Oh.

[01:27:39] Edward Yourdon:  
Generally speaking, Latin America and Africa are sound asleep. And generally speaking, Asia is very preoccupied with its immediate problems. You know, when the riots broke out in Jakarta a couple of months ago, I don't think that they were busy working on their year 2000 projects at the time. So, oh, and those are the obvious places. There is a statistic from the fellow in charge of Year 2000 at the United Nations that over half of the member nations of the UN have no national Year 2000 initiative. Nobody in charge.

[01:28:18] Art Bell:  
Wow.

[01:28:18] Edward Yourdon:  
Now the third world countries are an interesting combination of good news and bad news. The good news is that most of the computers are concentrated in the hands of government. The government runs the phone company and the airlines and the banks and so on. So at least you know where all the computers are, as compared to the U.S., where it's everywhere. We don't even know where half the computers are. The bad news, unfortunately, is the governments generally are you know bureaucratic and slow and don't have enough money and so on. The good news is that the third world countries don't have as many computers as we do, but the bad news is that it's all older computers, much more vulnerable to year 2000 problems. If we just go down the list, I think we're going to have some serious disruptions in the case of raw materials that a lot of our manufacturing companies depend on

[01:29:05] Art Bell:  
Of course.

[01:29:05] Edward Yourdon:  
From Africa and South America.

[01:29:07] Art Bell:  
Of course.

[01:29:08] Edward Yourdon:  
Whether it's mining materials or you know bananas or coffee beans, and the possible vulnerabilities in terms of global banking and global telecommunications, and so on, is actually pretty scary to think about. Even if we get all 11,000 of our banks working, if the Japanese banks aren't ready, if the German banks aren't ready, and so on, there are going to be some very serious consequences.

[01:29:31] Art Bell:  
The Japanese hold an awful lot of our bonds.

[01:29:36] Edward Yourdon:  
That's right.

[01:29:37] Art Bell:  
An awful lot of our bonds, and but then on the other hand, if everything closes down, they can't really very well demand a money because nothing's going to be throwing going through the pipeline. So, the possibility of a global depression is pretty high on the list.

[01:29:58] Edward Yourdon:  
Well, again, you're asking economics questions of a computer geek. What I can contribute to the conversation is the following: Some Japanese companies are under the illusion that they don't have to worry about this because a lot of their calendars are based on the year of the emperor. They have a relatively new emperor, so they don't think they're going to be exposed to the 2000 problem, except for the fact that they're using American computers with American hardware clocks down at the bottom.

[01:30:26] Art Bell:  
So they are exposed.

[01:30:27] Edward Yourdon:  
Now, the interesting thing about Japanese banks, in particular, and generally speaking, Japanese companies is that a lot of their computer systems are customized, you know, with specific idiosyncrasies. Whereas in the United States, most of our banks, especially the smaller ones, are using packaged software, so that as long as the package vendor gets his software year 2000 compliant, your problem is taken care of. The Japanese, I think, are likely to find that they've got a lot more work to do than we do.

[01:31:03] Art Bell:  
All right, here's the fax. Your guest is addressing three problems which will affect the average person, but there is a fourth. Would you ask him about it, please? It's the government and public safety problems. In other words, fire departments, police department, sheriff's departments, ambulance services, blah blah blah, all that kind of stuff, and of course the government itself. And I've got another question about the government, but that all of that is something unto itself, virtually affected by all these other problems you and I have talked about. But public safety,

[01:31:41] Edward Yourdon:  
Sure. Public safety, especially at the local level, is an issue. There was a survey, I think, this spring, if I remember correctly, to see what the reaction or attitude about all of this was at the municipal level, at the level of towns and cities and counties and so on. And well over half, about 55% of these municipalities, believe that the year 2000 problem is not going to affect them in any way, and therefore they're not doing anything about it. And if you think about it for a moment, based on everything we've talked about, it they are very, exposed. Modern day fire engines and emergency ambulances and so on have got embedded systems in them that are very date sensitive. If the 911 communication system goes down, if the lights go out, if the town happens to be located near a chemical plant, I mean the list goes on. So yeah, I mean I know you're going to want to ask about big government, but if all of this stuff causes trouble, the first concern that an average citizen is going to have is you know what's going on in my neighborhood.

[01:32:50] Art Bell:  
Oh yeah.

[01:32:51] Edward Yourdon:  
If a fire breaks out of my house, can I assume that the police department or the fire department will be there?

[01:32:55] Art Bell:  
If I have a heart attack, can I assume the ambulance will be there?

[01:32:59] Edward Yourdon:  
Now we know that even with normal emergencies like this hurricane in North Carolina, it often takes two or three days or a week or so for FEMA or some of the national emergency centers to show up. One of the other things that you really have to keep in mind about this whole year 2000 problem is that it's pervasive. Our emergency response and disaster relief organizations and so on are all predicated on single point failures. You know, there's only one hurricane that we have to deal with right now.

[01:33:31] Art Bell:  
So FEMA can help. FEMA can rush down to North Carolina.

[01:33:34] Edward Yourdon:  
Well, not only FEMA, but you know, volunteer organization, Red Cross, country will pitch in and help. That's part of our culture. If a hurricane hits every town at the same time, you got a different situation.

[01:33:45] Art Bell:  
That's for damn sure. All right. Before I get to my other government question, well, really, this is what about our military now? We live in really strange times. Terrorism, the big, the bad thing waiting on the horizon for us. People threatening to attack us, and all the rest of it. Our military. How's our military doing on Y2K missiles, ICBMs, cruise missiles? Blah blah blah. Right on down the line. Pretty computer dependent. Our military, our defense, right?

[01:34:20] Edward Yourdon:  
Very much computer dependent. The Defense Department probably has the largest single collection of computer systems of any branch of the government.

[01:34:28] Art Bell:  
Ah.

[01:34:29] Edward Yourdon:  
Much of which is extremely old, written in very arcane computer languages 20 or 30 years ago. And I should say that I have no access to any confidential information. But the Defense Department itself is expressing concern about this. Secretary Cohen, Defense Department, Defense Secretary Cohen, wrote a memo which is publicly available on the internet on August 7th to the Undersecretaries of Defense and all the other bigwigs, saying that he was extremely concerned about the inadequate rate of progress in getting the problems fixed: weapon systems, logistics systems, payroll systems, the whole works. And of course, it's not just our military that has potential problems in this area, but every military around the world, including interestingly, the Russians.

[01:35:17] Art Bell:  
Yeah.

[01:35:18] Edward Yourdon:  
There has apparently been, and this is based on public testimony to Congress, some high-level exchanges between our military and theirs, in which our military folks have said to the Russians, "By the way, if your computer systems stop on January 1st, don't think that it's a malicious attack on our part. Please don't push the buttons."

[01:35:38] Art Bell:  
Did you know that there was a launch, an announced launch from Scandinavia not long ago, which caused the Russians to come within about two minutes or less of a full retaliatory strike against us because for some reason they hadn't been notified of the launch and they saw this as something over toward them from us?

[01:36:03] Edward Yourdon:  
Well, there's a long history of glitches, problems, accidents, and so on. One of the early stories about our missile defense software is that it detected the moon as an incoming missile.

[01:36:16] Art Bell:  
Really?

[01:36:16] Edward Yourdon:  
So, I mean, even under normal circumstances, things are problematic, and obviously this raises the stakes quite a lot. I think the biggest concern of all that the military seems to have, though, is the opportunity this might present for either terrorist attacks or low-tech countries like Iraq and China exploiting the situation, not necessarily attacking us. But you know, if I were Saddam, I might well be sitting there thinking, all I got to do is hang on for another 492 days,

[01:36:48] Art Bell:  
Yep.

[01:36:48] Edward Yourdon:  
And then I can march right down to Saudi Arabia and no one's going to stop me.

[01:36:51] Art Bell:  
That's what it is, 492 days and counting, huh?

[01:36:54] Edward Yourdon:  
I believe so, maybe 491, but it's somewhere in that range. I'll run my little program here and tell you if you want, but yeah, it's less than 500 days now. 491 days, 21 hours, 32 minutes, and 45 seconds.

[01:37:06] Art Bell:  
Oh my, you do keep current, don't you?

[01:37:08] Edward Yourdon:  
Well, it's-

[01:37:09] Art Bell:  
No doubt with a computer, huh?

[01:37:11] Edward Yourdon:  
Yeah, all of us year 2000 people, have got one of these little screensavers or little programs that-

[01:37:15] Art Bell:  
Counting down.

[01:37:16] Edward Yourdon:  
Does a countdown for us.

[01:37:17] Art Bell:  
Yeah, so our military's in trouble, and so when they talk about January 1st, 2000 as a drop dead date, it might have further implications than just the metaphor, huh?

[01:37:27] Edward Yourdon:  
It could conceivably, yes.

[01:37:29] Art Bell:  
All right, hold on, Ed. We'll come back in a moment. I have, I think, one other question. I'm sorry to be dominating so much Ed's time. And then we'll go to the phones, and you can ask the questions you want. And if you're one of the doubting Thomases, or people say, "Oh no, there's a silver bullet," then you're going to want to call for sure. I'm Art Bell. This is Coast to Coast AM.

[01:38:05] Art Bell:  
There's, we have an election coming up in 2000, and you know we have election machines now, and we have computers, and that's how we count up the votes in many, many, many cases. Would you imagine that there would be a problem with the election?

[01:38:34] Edward Yourdon:  
Well, I think if there are problems, they're going to predate November 2000. I mean, if you know some combination of all these bad things happen, there's going to be martial law in the major cities, and you know who knows what else.

[01:38:48] Art Bell:  
That was my next question.

[01:38:48] Edward Yourdon:  
But in back to the election thing, you know, we haven't been running computerized tabulating and so on all that long, and I think if there were serious problems during the first six months or so of 2000, and we were still going to have a normal election, I have a feeling we could go back to the old manual clunkers that we've been using for a long time. You might not have the TV studios being able to make their predictions as easily as they can now, but-

[01:39:22] Art Bell:  
If they're on the air.

[01:39:23] Edward Yourdon:  
If they're on the air, right.

[01:39:26] Art Bell:  
You know. Okay. Now, sort of an ultimate government question. You mentioned that President Clinton did indeed make a pretty much unnoticed speech or comments, a set of comments about Y2K. Is there a time? Do you think? And this is speculative, of course, but is there a time when the government, surely the NSA and you know agencies like that, they're aware of what could happen and was probably going to happen, and they're going to at some point push on the politicians, and at some point there's going to have to be a more dramatic speech or announcement by whoever's in charge, President Clinton, whoever, to the nation about this, isn't there? And when is that likely to come? Do you think?

[01:40:17] Edward Yourdon:  
Well, it goes back to the dates that we mentioned earlier. If we manage to get through April 1st without having New York State collapse, and if we manage to get through July 1st without having another 46 states collapse, and then August 22nd when the GPS satellite system rolls over, and the most interesting date of all is October 1, 1999. That's when the federal government begins its new fiscal year. If we were to get through all of that without having any problems, then perhaps the government might try to keep it very quiet until the very end. But I suspect that there are going to be enough dress rehearsal things that cannot be avoided or hidden or explained away. That sometime next year, I think we're going to see some more serious conversation from the government. But this is the big question that all of us have. Presumably, they know what's going on. Presumably, they have a sense of how serious it is. But whether they still think the problems can be solved, well, that seems to be the optimistic public posture thus far. You know, those who have a more skeptical view of government may be, you know, thinking conspiracy theories and so on. And I have no way of knowing what exactly is going on in the mind of Bill Clinton right now.

[01:41:36] Art Bell:  
No, nobody does.

[01:41:38] Edward Yourdon:  
Along with all the other things we're reading about.

[01:41:40] Art Bell:  
You mentioned GPS, and then to the phones for sure. GPS, a lot of things run by these global positioning satellites. Are they compliant?

[01:41:51] Edward Yourdon:  
Well, we don't think so. The problem that has been discussed most commonly is not a year 2000 problem, but simply a quirk. The satellites keep track of how long it's been since they were launched. That's their way of keeping track of the time. And by coincidence, after 1,024 weeks since the date of launch back in 1980, their internal clock rolls over to zero, very much like the odometer in a car.

[01:42:18] Art Bell:  
Right.

[01:42:19] Edward Yourdon:  
It happens to be the weekend of August 22, 1999. The satellites will keep running just fine, as best we know. The question is, what about the 10 million civilian devices down on the ground?

[01:42:30] Art Bell:  
Oh yeah.

[01:42:31] Edward Yourdon:  
In cars and ships and planes and whatnot.

[01:42:33] Art Bell:  
Right.

[01:42:33] Edward Yourdon:  
That may not have been programmed properly for it. Now, there's the second question of whether the satellite systems are going to work properly on December 31, 1999, and that has not been discussed as openly. And in fact, I don't have any personal information about that.

[01:42:50] Art Bell:  
What do you hear?

[01:42:51] Edward Yourdon:  
Pardon me?

[01:42:52] Art Bell:  
What do you hear?

[01:42:53] Edward Yourdon:  
I hear that there are year 2000 vulnerabilities specifically with December 31, 1999. In addition to the August 22, 1999 problems.

[01:43:05] Art Bell:  
Bad day to fly.

[01:43:08] Edward Yourdon:  
Well, I don't think you're going to have a chance. Even if the FAA makes it, which is highly doubtful, we've got 500-some-odd airports that are non-compliant.

[01:43:19] Art Bell:  
Five hundred.

[01:43:19] Edward Yourdon:  
We've got 290 commercial airlines, each of which have an average of 10,000 to 15,000 suppliers, including airplanes that are not compliant. Always. And at the very end of that chain, you've got the insurance companies. There was something that popped up on the internet this morning from Australia, indicating that the Australian aircraft insurance companies are thinking of withholding insurance.

[01:43:42] Art Bell:  
Oh, you know, I actually, I'm glad you mentioned that because there are articles running now, kind of behind the scenes, saying that U.S. insurance companies are quietly now notifying their customers that they are not going to insure them against any Y2K problem. You've been hearing about that?

[01:44:06] Edward Yourdon:  
Oh, sure. And where it's going to get really interesting. This again is where you'll start to see more visibility next year. Is that they're putting in year 2000 exclusions in the so-called D&O policies. Directors and officers of publicly traded companies are protected against shareholder lawsuits and so on by D&O policies. But the insurance companies are very quietly pointing out that when these policies get renewed, they all come up for renewal next year. It's not going to have a year 2000 coverage. So if you happen to be a director or officer of a publicly traded company, all of a sudden you face personal exposure to shareholder lawsuits and so on.

[01:44:46] Art Bell:  
Wow!

[01:44:47] Edward Yourdon:  
You're going to see a lot of rats jumping off the ship before it sinks,

[01:44:50] Art Bell:  
And there'll be a bunch jumping on the ship. What about the lawyers?

[01:44:56] Edward Yourdon:  
The lawyers are forming into two camps. Everybody has heard about the severe likelihood of you know lawsuits, punitive damage lawsuits, and so on. The estimates of that cost are well over $1 trillion at the moment. But it's also important to point out that there are defense lawyers helping their clients get prepared on the theory that some of them, like say an IBM, no matter what IBM does, it's going to get sued. You know, it's a professional company. They're doing their very best to not only fix their own computers, but you know, get their customers ready. Doesn't matter. They're going to get sued. It's just that's the way it's going to go. So the big companies, the IBMs and the General Motors, and you know all the big savvy companies are getting their defenses ready now, and that's another army of lawyers trying to make sure that their clients are behaving properly and doing the very best thing they can, so that at least they can avoid the kind of the triple damage punitive lawsuits, even if they do get sued for breach of contract or non-functioning products and so forth.

[01:46:05] Art Bell:  
Can the government step in and somehow stop all litigation? Somehow stop all litigation from occurring, and you know, and prevent all of this because that alone, I mean, there are so many things that if they go the wrong way, are going to be catastrophic. The litigation alone could be catastrophic.

[01:46:29] Edward Yourdon:  
Well, and not only catastrophic cost-wise, but it could paralyze the legal system and put out of business the very companies that we have to save. You know, the IBMs. You don't want to sue them into bankruptcy. The irony, though, is that so far the legislation has been of an entirely different nature. 12 states thus far have passed legislation protecting themselves. The state government itself is now protected against

[01:46:57] Art Bell:  
Lawsuits.

[01:46:57] Edward Yourdon:  
Yep, that's right. That's they're going to protect themselves first. There are apparently rumors and proposals and discussions behind closed doors at the federal level to pass so-called safe haven legislation in this area that we've been discussing. But as far as I know, it has not yet reached the point of formal legislation. The only thing that has come out is the proposal from President Clinton that he introduced in his speech back in July, the so-called Good Samaritan law that says if, as a company, you disclose your year 2000 compliance status, if you say, for example, my products are okay, and it then turns out you're wrong, as long as you've made a you know a due diligence kind of right best effort attempt at it, you cannot be sued for having disclosed information that subsequently turned out to be wrong.

[01:47:52] Art Bell:  
They're already doing that. Then all right, let's try the phones. East of the Rockies, you're on the air with Art Bell and Ed Yourdon. Good morning. Where are you?

[01:48:00] Caller 1 (Rolando):  
Good morning. I'm Rolando. I'm calling from New York.

[01:48:03] Art Bell:  
New York City?

[01:48:04] Caller 1 (Rolando):  
Yes, sir.

[01:48:05] Art Bell:  
Okay, that's Ed's old home.

[01:48:07] Caller 1 (Rolando):  
Yep. And I would like to share something with you that appears in the Daily News about five days ago.

[01:48:13] Art Bell:  
All right.

[01:48:15] Caller 1 (Rolando):  
About the Federal Reserve. It says the Federal Reserve is planning to have extra cash on hand in case Americans want more cash in their pocket.

[01:48:24] Art Bell:  
Yes. Oh, yes.

[01:48:24] Caller 1 (Rolando):  
On the eve of the new millennium.

[01:48:26] Art Bell:  
Yes.

[01:48:27] Caller 1 (Rolando):  
By the end of the new year, $200 billion in currency will be storing government vaults up on the $160 billion normally held in reserve.

[01:48:39] Art Bell:  
Yes, we've already covered that earlier in the show. That's absolutely correct. But unfortunately, that represents an extra $50 billion, and you may want to repeat to him what that means if people go down and want to withdraw their money.

[01:48:56] Edward Yourdon:  
Well, just to the arithmetic, $200 billion, take all of it divided by 260 million American citizens. That's a little under $1,000 a person. The average income per family in the United States is about $36,000. So the average family spends about $3,000 a month just on normal living expenses. If the average family decides that they'd like to have a month's worth of cash under their mattress, I suspect that the government won't have enough cash. The fact that they're announcing these plans now interesting. You know, one has to wonder why are they talking about this now rather than next year. But in any case, the United States is doing it. Australia is doing something similar. New Zealand has made a similar announcement within the last few days. So presumably, they're trying to persuade the population that, you know, that should there be a demand for cash, that they'll be ready. And it's all psychology. It's all psychology.

[01:49:55] Art Bell:  
Well, our entire economic system is all psychology, isn't it?

[01:49:59] Edward Yourdon:  
Yeah.

[01:50:00] Art Bell:  
So.

[01:50:00] Edward Yourdon:  
Confidence game.

[01:50:01] Art Bell:  
Well, confidence game. Yeah, that we have confidence, and so that's probably why they're making the kind of announcement that they're making now. You know, they're listening to you now in New York City, intently, of course, and that's where you moved from. I take it New York City is not exactly the place you'd want to be. Maybe in the middle of Times Square, whooping it up with a group, huh? January 1st, 2000.

[01:50:28] Edward Yourdon:  
Well, you know the biggest concern that I think we have to have here is not just New York City, but all of the cities across the northern belt of North America. So it's Boston, Chicago, Minneapolis, all the Canadian cities have the obvious dilemma that if things go wrong, it's going to be in the middle of winter. It's going to be very cold. You know, New York is a terrific city. I lived there for 30 years, and New York has managed to put up with a lot of problems, but only usually one problem at a time. You know, the subways go on strike. Well, you know, people get along, but if we have this combination of problems all occurring simultaneously in any of the big cities, well, I lived in New York in 1977 in July when the lights went out and the looting began about five minutes later.

[01:51:15] Art Bell:  
Yeah, I know. I was in Newark. I saw them go out.

[01:51:18] Edward Yourdon:  
Yep. So you know, if it's really cold and the lights are out for a day or so, you know, things will get back to normal. But if the airport shut down, the hospitals are closed, the subway stop, et cetera, et cetera, et cetera, for more than a few days, and whether it's New York or Boston or Minneapolis, I think you're going to be facing some really severe social problems. People are going to get hungry. People are going to be cold. People are not going to be able to flush their toilets. I mean, you know, it just goes on and on.

[01:51:44] Art Bell:  
Going to be in bad tempers, huh? I never even thought about the toilets. My God, not alone. That's an ugly thought. West of the Rockies, you're on the air with Ed Yourdon and Art Bell. Hello.

[01:51:54] Caller 2:  
Hello?

[01:51:55] Art Bell:  
Yes, hi. Where are you?

[01:51:57] Caller 2:  
Oh, hi. I'm in Sacramento.

[01:51:59] Art Bell:  
Okay.

[01:52:03] Caller 2:  
Hi, Art. Hi, Ed. I have a couple of questions. One, I have a money market account, and I had been hesitant about doing any kind of investing. My thought was just to withdraw the money and stick it in a safe deposit box till everything blew over. Ed, what are you gonna do?

[01:52:23] Art Bell:  
Well, that's not exactly a fair question.

[01:52:27] Edward Yourdon:  
No, but I'll give you a general answer. Just get back to some discussion we had earlier. What I am going to do is make sure that I don't have all my eggs in one basket. I won't have all my money in one bank or one safe deposit box or one form of asset. I won't put it all in gold or all in cash or all in mutual funds because the risks that we face here are so varied and so unknowable that no matter how clever you think you might be in terms of choosing one strategy, you might be blindsided. I'm sorry. So I'm going to do my best to sprinkle it around and make sure that you know I've got it in several different forms and several different places. You know, without any debt, as best I can. Now, you know it's easy to say that, but as we were chatting earlier, there are some areas where it's not at all easy to put this into practice, especially if you're talking about retirement account. That's very you. You don't even have the option of keeping that in your own physical control. If you decided you wanted to have all that money in the form of gold, you have to keep it. Generally speaking, at some financial institution, which then puts it at risk.

[01:53:43] Caller 2:  
Yeah, my money is liquid right now. Just you know, I have a money market account and I have a Roth IRA. You know, something else I had noticed. I've talked to several bankers, several big institutions, and most of the most of them have been quite evasive. This

[01:54:00] Art Bell:  
Yeah, I know.

[01:54:01] Caller 2:  
With this real plastic smile, and you know, it's a sugar coating. And I figured that, you know, I'm not going to walk in ignorance. There's no way. I've been obtaining information, talking with others, and you know what? I have noticed most of my friends are really in denial about this whole thing. And for me personally, I plan on making a prudent reserve financially, food-wise, you know, because what's the worst that can happen? At least I have a stock, I have food for in case there's a disaster. This can't happen.

[01:54:37] Art Bell:  
All right. Well, actually, you've been hearing, thank you, a lot of the worst that can happen. I mean, social unrest. Was. I talked to Gary about this as a movie making the circuit right now on the HBOs of the world called The Trigger Effect. You saw that movie?

[01:54:55] Edward Yourdon:  
I haven't seen it, but I've heard about it.

[01:54:57] Art Bell:  
Yeah, okay.

[01:54:58] Edward Yourdon:  
I know the theme. What happens? Do the lights go out in Los Angeles? I think.

[01:55:02] Art Bell:  
Well, they stay out for you know a fairly protracted period of time, somewhere past two or three days or something. And for the first day or two, people are pretty cool, and then things start going to hell real quick. And I don't know if that's Hollywood portraying something that's real inaccurate, or I have a sinking feeling it probably is real inaccurate. You feel the same way?

[01:55:28] Edward Yourdon:  
Not having seen the movie, I really can't comment, but I think most serious people would agree with you that if the lights stay out for more than a few days, it starts causing all kinds of problems. First and foremost, possible water contamination. You know, you don't want to have cholera, dysentery, and-

[01:55:48] Art Bell:  
That's right. That's right.

[01:55:49] Edward Yourdon:  
Typhoid spreading around on top of everything else.

[01:55:52] Art Bell:  
I had never thought that the toilets might not flush, but they might not, huh?

[01:55:57] Edward Yourdon:  
Well, if the toilets not flushing, I mean that I mean I had that experience in 1977 living in a high-rise apartment building. You need electricity to power the pumps. You get the water up to flush the toilets, etc. And if the power goes out in the water purification plants, for any urban center, this is a serious problem.

[01:56:18] Art Bell:  
What are you doing in New Mexico for that eventuality?

[01:56:24] Edward Yourdon:  
I happen to live in an area of New Mexico where every house has its own well. I mean, not for any particular reason; it's just that there's an aquifer that's readily available. I'm in the process of installing solar panels on the roof right now, as well.

[01:56:40] Art Bell:  
So you're living-

[01:56:40] Edward Yourdon:  
Which lots of people are doing.

[01:56:41] Art Bell:  
You're really living what you're preaching, aren't you?

[01:56:43] Edward Yourdon:  
Oh yeah, yeah, absolutely.

[01:56:45] Art Bell:  
All right. I take it, and I pray that you are good to go for the final hour here.

[01:56:50] Edward Yourdon:  
Yes, I can make it.

[01:56:51] Art Bell:  
Excellent. All right, stay right there. Ed Yourdon is my guest, and if you didn't digest what Gary North told you, maybe you're going to digest what Ed Yourdon is telling you. If not, you should go to the doctor and have your system...   I'm sure you get the idea. It's called Two Digits for a Date. It was done for us. Ed, your book Time Bomb 2000, the latest one, very provocative title. Where people, I assume, and I probably shouldn't, but I assume people can get that in bookstores pretty much across country.

[01:58:53] Edward Yourdon:  
They should be able to. Yeah, it's in all the Barnes & Noble stores and Borders and Benjamin bookstores, basically everywhere at this point. Or you can get it off the internet at Amazon or any of the other online bookstores.

[01:59:07] Art Bell:  
All right, and we of course have links up to you, so folks can go to my website. Just go down and see the name Ed Yourdon. Click on that. Here's a fax from Jenny in Boston. Kind of flip, she says, "Art, just thought, ask Ed, why doesn't the U.S. government hire Bill Gates to solve the year 2000 problem? Surely, let me finish. Surely, he knows how to fix it. Of course, since Reno pissed him off, perhaps they could not afford his services."

[01:59:32] Edward Yourdon:  
The problem is that some people are serious about that. They really think that Bill can wave a magic wand and do it.

[01:59:41] Art Bell:  
Yep, he can't.

[01:59:42] Edward Yourdon:  
No, no.

[01:59:42] Art Bell:  
All right, and one other fax, and then back to the phones. And this is from Napa Valley, California. Natural gas, dear Ed. You know, I've known about the electricity going out for some time now, but my home is heated by natural gas, PG&E, will the gas flow likely stop? Or are they in trouble too? Or is that a better bet?

[02:00:07] Edward Yourdon:  
That area has not been covered and researched as widely. I don't think Senator Bennett, for example, has had any hearings on that. There was a conference a couple of months ago of natural gas suppliers and distributors and so on, who seem to be more expressing more concern about hackers and terrorist attacks than they are about year 2000 problems. I have to assume that they are subject to the same vulnerabilities that we've been talking about with everything else. The gas pipelines, the distribution mechanism, there must be embedded systems, but I don't have the specific details.

[02:00:45] Art Bell:  
Okay. Honest answer. And I've had this before, but you're the right guy to ask because you're the technical guy. It says, dear Art, since no one has asked this obvious question, please ask. If the power grid, another critical system, computers simply can't reset their internal clocks to a pre-2000 date until they can be fixed. If date critical applications like billing are being run on the system, they can be removed and moved to compliance systems until the problem is fixed. So can people just when the time comes not go to 2000, but set their computers back to some other date until it gets fixed?

[02:01:26] Edward Yourdon:  
Yeah, the term that is used for that within year 2000 community is encapsulation. You have to be a little careful about it. You might think of just turning the clock back a few years for the heck of it. But one of the things that we're facing with this whole rollover problem is that Monday, January 1st of 2000 is in fact a I'm sorry, it's a Saturday. It's a Saturday. So. January 1st of 1900 was a Monday. 2000 is a leap year. 1900 wasn't.

[02:01:58] Art Bell:  
Oh.

[02:01:59] Edward Yourdon:  
So you've got to be a little bit careful about this. If you have any computer system that cares what day of the week it is, that cares whether or not it's leap year, whether or not February 29th is a legitimate date or not. So it turns out that and I didn't know this before I got involved in the field a couple of years ago in this particular area, the cycle of days of the week and leap years repeats every 28 years. So if you set the clock back to 1972, then you preserve those cycles, which is terrific, except for a few little problems. And this is really true throughout the year 2000 field. The devil is in the details. The intellectual nature of this problem is trivial, but it's all the details. You cannot set a PC running DOS back before 1980. So it's a terrific strategy for some mainframe systems, but not for PC systems, and not for computer systems that might have some other hard-coded dates embedded within. So you know it's one more silver bullet that's been proposed, and that may turn out to be a useful solution in some limited cases, but it won't solve everything everywhere all the time. Unfortunately.

[02:03:09] Art Bell:  
All right. Now here's something I thought just blew me away. We had a prospective client that was going to come on the air. For I know they still may, and they had a test program to see if your PC was compliant, your year 2000 compliant. And I raged back at the salesperson who was negotiating the deal. I said, "You're out of your mind because, of course, brand new PCs are compliant." And you know what? I was so wrong. I was so The fact of the matter is, we've got PCs rolling off the assembly line right now that are not compliant. Don't we?

[02:03:51] Edward Yourdon:  
Right, right, right.

[02:03:52] Art Bell:  
That's insane.

[02:03:53] Edward Yourdon:  
Yeah. Well, this came to light last October when NASA bought 600 PCs from Compaq, reputable.

[02:04:01] Art Bell:  
Oh yeah.

[02:04:01] Edward Yourdon:  
Leading firm.

[02:04:02] Art Bell:  
I've got one of their laptops. I love it.

[02:04:04] Edward Yourdon:  
You know, and I don't intend any criticism of them at all. But it turned out that NASA was one of the very first organizations to decide that they really ought to test every single one of their machines, and they found that roughly half of them were defective. And these were vintage, you know, fall '97 machines.

[02:04:22] Art Bell:  
Now this is defective from a Y2K perspective, right?

[02:04:25] Edward Yourdon:  
Yeah, it was defective at the hardware level. The thing that people need to keep in mind about their PCs is that you can have problems at about four different levels. Actually, Microsoft is now quoting seven levels. But the first question is whether the hardware works correctly, and then the second level is whether the operating system works correctly. Windows 3.1, for example, is not compliant. Windows 95 is sort of compliant. The Mac operating system has always been compliant. Then there's a third level of application programs. If you're running an old version of Quicken, it may not be any good, even if the hardware is okay.

[02:04:57] Art Bell:  
I am. Damn.

[02:04:58] Edward Yourdon:  
The fourth level on top of that is stuff that you may have written. For example, in the spreadsheet program, maybe you're doing your own kind of stock market portfolio analysis. There's nobody necessarily preventing you from creating your own year 2000 problems. But anyway, the stuff that's come out of the PC hardware companies has been usually because they recycle the parts from older machines, so that you may have a nice vintage 1998 PC, but it might have some old stuff inside, disk drives, BIOS chips, and so forth.

[02:05:29] Art Bell:  
Yeah. God, I- and then the- one last thing, the applications themselves. I have a really neat program in one of my PCs. It's got a UHF receiver in it. It's a full size card, one of the old big full size cards, and I've got an antenna on my house, and I receive direct NOAA satellite photographs on my PC, and then process them just like a TV station does, right here at the house. And it is incredibly time and date sensitive because of course satellites have got to be over you. It's got to be looking at a certain frequency at a certain time. As the satellite comes over, it paints the weather picture. And I'd almost be willing to bet that's gone and is not compliant.

[02:06:17] Edward Yourdon:  
Well, the standard answer for something like that is find out who developed that software and hopefully they're still in business.

[02:06:24] Art Bell:  
Call them up and.

[02:06:25] Edward Yourdon:  
Well, actually, you should be able to get on the internet. If they're a reputable company, they've got a website. They've got a little year 2000 section, and they'll have information in there. You know, if you're lucky, it'll say this software has always been compliant because we're smart guys. If you're not quite so lucky, they'll say, well, if you're using anything more recent than version such and such, it's okay. Otherwise, you have to upgrade for 25 bucks.

[02:06:51] Art Bell:  
And or if you get a letter from them saying we have a committee working on the problem.

[02:06:56] Edward Yourdon:  
Yeah. Right. Right.

[02:06:57] Art Bell:  
All right. First-time caller line, you're on the air with Ed Yourdon. Good morning. Hello.

[02:07:03] Caller 3 (Marcia):  
Hello.

[02:07:03] Art Bell:  
Hello, you're on the air.

[02:07:04] Caller 3 (Marcia):  
Hi.

[02:07:05] Art Bell:  
Hi.

[02:07:05] Caller 3 (Marcia):  
Hi, Ed. Hi, Art.

[02:07:06] Art Bell:  
Hi.

[02:07:06] Caller 3 (Marcia):  
This is Marcia from Dallas.

[02:07:08] Art Bell:  
Dallas, yes, Marcia.

[02:07:09] Caller 3 (Marcia):  
I had a question for Ed. A few times tonight, he kiddingly referred to himself as a computer geek when we've been asking him some questions.

[02:07:17] Art Bell:  
Yeah.

[02:07:17] Caller 3 (Marcia):  
I wanted to call upon that area of his expertise to help explain a concept to some of us who are pretty, well, should I say, computer ignorant?

[02:07:26] Art Bell:  
Sure.

[02:07:27] Caller 3 (Marcia):  
It's easy enough to understand how date dependency thing can affect the average household in terms of billing problems, say from the water company, phone company. But how does the date dependency issue come into play relative to the actual delivering of the water to our house?

[02:07:47] Art Bell:  
Okay, yeah, good question.

[02:07:49] Caller 3 (Marcia):  
Yeah, I mean, we keep throwing around this whole-

[02:07:51] Art Bell:  
No, there's a fine- No, you'll get a fine answer. Just pause for a second. Listen.

[02:07:55] Caller 3 (Marcia):  
Okay.

[02:07:55] Edward Yourdon:  
Sure. Well, whether it's water delivery or electricity or anything else, the thing we're concerned about, generally speaking, is that a lot of these devices and systems, manufacturing distribution systems and so on, have got these little microchips, the same kind of thing that you got in your digital watch or in your microwave oven, it's a literally a little chip, you know, the size of your thumbnail, that has computer logic to do whatever the designers wanted it to do. One of the common functions is that they keep track of how long it's been since the device was calibrated, or how long it's been since it coordinated the date and time with some other device, or when it's supposed to open a valve or close a valve, or how long it's supposed to keep the valve open.

[02:08:44] Art Bell:  
Yeah. Okay.

[02:08:44] Edward Yourdon:  
So you know, a lot of these little microchip things are very much aware of date and time, and if they suddenly think that it has become January 1, 1900, depending on how they were programmed by the original engineers, they may decide that they've gotten out of sync with another device that they're communicating with, or that it's been 98 years since the device that they're attached to was last calibrated, or they may think, as I was saying earlier, that it's Monday, January 1st of 1900. So, in the case of an elevator for an office building, you know, the whole question about whether they're supposed to be running on their weekday schedule or weekend schedule gets out of whack. So that, in general terms, is the problem that they've got clocks built in for a purpose. Where it really gets devious is the case where the embedded system has no obvious, logical, well-advertised date function, but the programmer made use of the internal clock anyway, just for his own devious purposes, and never documented it.

[02:09:46] Art Bell:  
Does that answer your question?

[02:09:48] Caller 3 (Marcia):  
Well, yes, it does. And I emailed Ed yesterday, and I told him that I threw this around with a lot of my friends, and that's pretty much what I hear back from them. Them is oh well, big deal. So your bills will be screwed up. But I mean, it's much more far-reaching than that. It's just that I don't have any kind of an explanation to give back to them.

[02:10:12] Art Bell:  
And the really important thing to note is that if you're not being delivered any water, then the bill is sort of academic. All right, all right. Thank you very much for the call. Take care and good luck. Wildcard line, you're on the air with Ed Yourdon. Good morning.

[02:10:28] Caller 4 (Harry):  
Yes, good morning. Hello, Art and Ed, this is Harry from St. Louis.

[02:10:31] Art Bell:  
Yes, sir.

[02:10:32] Caller 4 (Harry):  
I think that my question may have been answered in the beginning of this segment, but I'd like to ask it again anyway, just-

[02:10:37] Art Bell:  
Sure.

[02:10:37] Caller 4 (Harry):  
To make sure I can get some details.

[02:10:40] Art Bell:  
Sure.

[02:10:41] Caller 4 (Harry):  
It's probably a dumb question, but some other people might be thinking about it. What would happen if the leaders of the world got together and just decided that they were going to rename 2000 1900?

[02:10:53] Art Bell:  
Yeah. Well, you're right. It just got answered. Is there any other way to answer it other than the way you just did, Ed?

[02:11:01] Edward Yourdon:  
Well, I think it does need to be emphasized that there are lots of computers that have been programmed to behave appropriately depending on whether it's a weekday or a weekend, and certainly there are lots of computers that really need to know whether this is a leap year or not. So, if the leaders of the world arbitrarily decide that this is 1900 all over again, you know that's not going to change or fix the computer logic necessarily.

[02:11:29] Caller 4 (Harry):  
But would the damage be as catastrophic?

[02:11:36] Edward Yourdon:  
It's hard for me to say. I think the problem here, once again, is that you're searching for a single silver bullet solution that just isn't going to happen. I mean, even if we could agree that this was technologically possible, the chances of getting all the world leaders to agree on anything, as you know, is virtually zero. And then, you know, actually tracking down all these computers where there are some hard coded dates inside of it, where the computer says, "I know that everything I've done has taken place after 1980." I mean, that's the way the hardware is designed on every Intel PC. As far as it's concerned, the origin of time is January 1st, 1980. Period.

[02:12:22] Caller 4 (Harry):  
Well, how do those computers deal with anything before that period?

[02:12:28] Edward Yourdon:  
The programs, you know, can be programmed to deal with earlier dates. But when you boot up the hardware, as far as the hardware is concerned, you know, the current date, today's date, has got to be something after 1980 and that's going to, I think, continue to be a problem.

[02:12:48] Caller 4 (Harry):  
Okay, well, I'm going to take that remote viewing course from Colonel Dames and get busy on the problem.

[02:12:55] Art Bell:  
All right, thank you very much. East of the Rockies, you're on the air with Ed Yourdon and Art Bell. Good morning.

[02:13:00] Caller 5 (Marcia):  
Good morning, Art. Good morning, Ed. This is Marcia in Fort Smith, Arkansas.

[02:13:04] Art Bell:  
Hi, Marcia.

[02:13:05] Caller 5 (Marcia):  
Listening on KWHN 1320 AM.

[02:13:07] Art Bell:  
Thank you.

[02:13:08] Caller 5 (Marcia):  
You're welcome. One quick word of advice for you, Art, before I ask Ed his question.

[02:13:14] Art Bell:  
Mm-hmm.

[02:13:15] Caller 5 (Marcia):  
Buy a bag of lime.

[02:13:17] Art Bell:  
Lime?

[02:13:17] Caller 5 (Marcia):  
Yes. For the toilets.

[02:13:19] Art Bell:  
Oh, oh, really?

[02:13:20] Caller 5 (Marcia):  
About half a cup for each use ought to do it.

[02:13:22] Art Bell:  
Oh, good advice. Thank you.

[02:13:24] Caller 5 (Marcia):  
You're welcome. Ed, I saw in the news the other day where a university, I believe it's back east, is offering a Y2K technician course. In seven weeks, they are teaching programmers COBOL, and then they're turning them loose.

[02:13:41] Art Bell:  
Hey, Marcia, Marcia, Marcia, I'm going to stop you because we're near the bottom of the hour. I want to hold you over. You're asking a really good question. So, Marcia, hold on. We'll be right back to you, Ed. Hold on. Ed Yourdon is my guest. If you've missed this program, well, too bad.  Me too. I'm Art Bell.

[02:14:33] Art Bell:  
Final segment. You're not used to staying up this late, are you?

[02:14:36] Edward Yourdon:  
Not since I was a younger fellow, programming all night long.

[02:14:40] Art Bell:  
No. Well, I thank you for doing that. I used to do that too. I used to stay up. As a matter of fact, programming is, it's like an addiction. Actually, isn't it?

[02:14:51] Edward Yourdon:  
It can be. Yeah. Yeah.

[02:14:53] Art Bell:  
It was for me for years. I cut my teeth on the old Commodore 64 and used to program in BASIC and compile programs, and it was like I would go until I couldn't go anymore, and then I'd fall into bed and sleep for copious amounts of time, and get up and do it again. It was sick. All right, first-time caller line, you're on the air with Ed Yourdon.

[02:15:22] Caller 6 (Harold):  
Hi.

[02:15:22] Art Bell:  
Hi.

[02:15:22] Caller 6 (Harold):  
This is Harold, Vegas.

[02:15:23] Art Bell:  
Hello, Harold.

[02:15:24] Caller 6 (Harold):  
Hi, I was wondering about the airplanes, like Airbus and Boeing. Are they compliant yet?

[02:15:30] Edward Yourdon:  
Boeing has put out some press releases indicating that they have found minor problems on some of their planes. They claim that none of them would make the planes unsafe to fly, and that all of the problems will be fixed by the end of December 1998. You can take that at face value. Yeah, I understand. There are rumors that Airbus may have more problems. I don't know any details about that. I've gotten email from pilots of various airplanes. Some of whom say everything's fine, and others who say that there's no way that they're going to fly a plane. My guess is that the planes will probably be okay. Certainly, all the airlines are putting pressure on the aircraft manufacturers. Certainly, companies like Boeing are working on it. Boeing and Airbus, McDonnell Douglas, and so on. Those are, you know, obviously very well organized engineering companies whose software has typically been subject to a lot more scrutiny and regulation than your average run-of-the-mill software has. So, of the entire range of things that may bring commercial air traffic to a halt, I think the aircraft systems are probably the least worrisome or the least vulnerable.

[02:16:50] Art Bell:  
How about air traffic control?

[02:16:52] Edward Yourdon:  
That's at the top of the list. Yeah, the debate continues to rage on that. Up until a couple of months ago, every report from GAO and OMB and so on was giving the FAA a grade of F. It started to attract a lot of public attention back in January of this year when it came out public, it was in the Times and in congressional hearings that IBM had formally notified the FAA in writing that the 40 mainframe computers that are used for air traffic control were guaranteed not to work, and that IBM could not would not fix them because they had stopped selling these machines 10 years ago. Now more recently, the FAA hired two retired IBMers as consultants to take a look at the hardware. And the public statement from the FAA was that they've decided that that hardware will work, and they've also made public announcements. This is from a the new director, the head person of the FAA, that they will, by God, be ready. Even more recent than that, this is all within the last week or so. Some of the progress statements that the FAA was making have been severely disputed by the GAO auditors. Now, this is an organization whose track record, when it comes to large, complex systems modernization programs over the last 15 years, has been utterly abysmal. They've canceled at least one major modernization program. So, you know, if you're a gambling person, I've written a little essay on my website saying, you know, what if year 2000 was like a game of baseball? If you were putting your life savings on the line based on whether a pitcher or a batter was going to save the game. You at least ask for their record. You know what's your batting average? The FAA's batting average is pretty miserable.

[02:18:52] Art Bell:  
Okay, caller.

[02:18:53] Caller 6 (Harold):  
Yeah, yeah. My major part was that everybody's talking about planes falling out of the sky at midnight our time.

[02:19:01] Edward Yourdon:  
No, no, no, no, no. No, no. The planes won't fall out of the sky. And if there were any risk of the planes having that level of problem, it would be discovered by Boeing and other companies well in advance.

[02:19:14] Art Bell:  
However, have you ever seen the air traffic pattern over Kennedy? It's a mess. All right. Well, that'll do for that call. And I, you know, I'm neglectful here. I'm sorry, Marcia. You're back on the air again with Ed Yourdon.

[02:19:29] Caller 5 (Marcia):  
Good. No problem with that. Very interesting conversation. Anyway, this university is evidently going to be turning out seven-week wonders, Y2K technologists trained in COBOL. I had already heard on a Senate hearing that for every four and a half lines of code that are scrubbed, an error is introduced into the system. What's going to happen when these new people start working?

[02:19:54] Edward Yourdon:  
Okay, it's the University of Maryland you're talking about. I think it's the only one back east that has that particular program. And like everything else, it's better than nothing. It's not clearly going to be the ultimate solution to anything, but it'll provide a few more COBOL programmers. That is not really where we have the problem at the moment. We've got more tools and automated helpers and things like that for the COBOL programs than anything else. We really need people who can fix old assembly language programs and some of the other more arcane languages. But you've raised a very interesting point. If it's a relatively young, inexperienced person who's gotten a seven-week crash course, he's not going to be a heavyweight programmer. I don't care how smart he or she might be. And one of the problems with a lot of this non-compliant software is that, as I had said at the very beginning of the program, it was written 20 or 30 years ago in a period where you had to pull every trick in the book. Every you know, write the most intricate, squeeze tight logic to make it work. It's not the sort of thing that a 21-year-old kid with seven weeks of training is going to be able to get in and fix without introducing, as you were saying, a lot of brand new bugs. Okay, it's not 1 out of 4. By the way, it's more like 1 out of 100 or 1 out of 1,000. But even so, that's still enough to cause a lot of trouble

[02:21:22] Caller 5 (Marcia):  
With billions of lines of code to be scrubbed.

[02:21:25] Edward Yourdon:  
700 billion lines of code. That's the global inventory of software.

[02:21:29] Caller 5 (Marcia):  
One other question: Southwestern Bell and its subsidiaries, including Nevada Bell, Art, are using the 60/40 approach to their correction. Their system will begin recognizing the digits zero through 59 as belonging year 2000 and 60 through 99 is belonging to the year 1900.

[02:21:52] Edward Yourdon:  
Oh. Well, that's a common strategy. I mean, the particular choice of numbers varies a lot, but the fundamental strategy is known as windowing. The whole point is that if you've only got two digits, then you can only deal with 100 years. But you can think of it as a window that looks into some arbitrary period between 1900 and 2099. The problem is not so much what Southwest Bell is doing with its own computer systems. You know that might work perfectly fine. The real problem is that if they have to exchange data with anybody else, you have to have compatible windows or some reasonably intelligent so-called bridge programs that can translate your windows into my windows without causing any trouble. That's where the problem is. The reason we're doing this windowing approach, by the way, is that in addition to fixing all the computer programs, which is hard enough, you've also got to make fixes in some cases to the database information.

[02:22:53] Caller 5 (Marcia):  
Right.

[02:22:53] Edward Yourdon:  
You know, a phone company's got billing records going back umpti-umpti years, and if you decide to expand the dates to a full four digits, then you have to go and expand all the dates in your database records, which is logistically impossible for most of these big companies. They just can't do it. It's too late.

[02:23:10] Art Bell:  
Okay, Marcia.

[02:23:10] Caller 5 (Marcia):  
Okay, thank you all very much.

[02:23:12] Art Bell:  
Right, thank you, and hold on just a moment, and I'm sorry to have to do this to everybody, but I ran a couple of wrong things, my fault. So I'm going to catch up here. Idiot who programs it. In this case, me. So I programmed the wrong thing into it, and I ended up with more commercial time because of that. So I'm the idiot, and that's the way it works. Pretty much with computers, and they're only as good as the people that are behind them, the human beings. And in this case, the human beings have been sort of out to lunch on this issue for well since the beginning, really. All right. Now, let's go here. Wildcard line. You're on the air with Ed Yourdon. I'm Art Bell.

[02:23:56] Caller 7 (Joe):  
Hi, Art. It's Joe. Persistence pays off.

[02:23:58] Art Bell:  
Where are you?

[02:23:59] Caller 7 (Joe):  
In the Boston area, and I'm the blind man you wrote about.

[02:24:02] Art Bell:  
Oh, that's right. Here's the man who's blind, Ed. What is your question?

[02:24:06] Caller 7 (Joe):  
I have a story, and I hope, Art, you'll get in touch with me. Ed, we had an experience up here, two stories actually in Boston with the MRI machines. One of the technicians did a test. He rolled his date over to the year 2000, and can you guess what happened?

[02:24:23] Art Bell:  
It probably stopped.

[02:24:25] Caller 7 (Joe):  
No, he ruined the drive.

[02:24:27] Art Bell:  
Oh, okay. You're kidding.

[02:24:29] Caller 7 (Joe):  
No, I'm not. They have to replace the drive. That's the first thing. Now the telephone company, they had a problem up here too with one switch. I think it was a year ago in New Jersey. This one little program that failed, and it took 8 to 15 hours. We couldn't make long-distance calls out of the Boston area. That's how bad this thing is, and I ought to know. I'm a blind person, and, Art, you are the only broadcaster who's decent to my people. And I hope you will get in touch with me soon. I hope you got my faxes.

[02:24:57] Art Bell:  
I did. I have your faxes.

[02:24:58] Caller 7 (Joe):  
How do I give you my cat, my picture? How do I get the picture to her? You. I want you to see her.

[02:25:05] Art Bell:  
Well, the mail. The mail. I mean, you send it.

[02:25:08] Caller 7 (Joe):  
Can I fax it? Or they say

[02:25:09] Art Bell:  
No. Don't buy it. Look. Pictures do not come out in faxes.

[02:25:15] Caller 7 (Joe):  
Oh, it's something I didn't know. See?

[02:25:16] Art Bell:  
No, they lousy. They come out black, and you can't really see them. So send me a picture in the mail.

[02:25:21] Caller 7 (Joe):  
Well, God bless you, and I hope you call because you're the only one of the few less decent man. Oh, one thing, Ed, I spoke to my Radio Shack. Oh, sorry, I spoke to a

[02:25:30] Art Bell:  
That's all right.

[02:25:31] Caller 7 (Joe):  
Radio Shack owner, and she says, "I don't care about Y2K. I'll just go in the woods. I'll drink out of my pool." I'm serious. These people are sick up here. We have sick society. They don't care one bit.

[02:25:42] Art Bell:  
Yeah. Thank you. We're we are kind of a strange. Americans are kind of a strange breed. And in that, it's like we've always been people who say there is nothing that we can't do. No emergency, no crisis, we can't meet if we apply ourselves to it. Except apparently this one.

[02:26:06] Edward Yourdon:  
Well, that's one of the very frustrating things about this. I mean, I'm all in favor of positive thinking and banding together and so forth. As we've just heard, there are a lot of people who refuse to accept that there's any problem at all. There's also an enormous debate going on within the year 2000 community as to whether we should essentially admit failure and begin doing contingency planning now, or whether we should pretend that everything is going to continue to be okay if we just work hard enough.

[02:26:35] Art Bell:  
I mean, here's a guy who I can tell you he doesn't have sight. He has been ostracized by his family. He lives alone as a sightless person. And even if you had all your faculties fully intact, this is one scary damn thing that lies ahead of us. But can you imagine? Can you imagine the plight of somebody like this man, probably depending on a social agency, barely getting by, and this thing looms ahead for him. It's unimaginable.

[02:27:07] Edward Yourdon:  
Well, it takes something a bit less extreme. People who are on major medicine, diabetics, are a good example.

[02:27:18] Art Bell:  
Yup.

[02:27:19] Edward Yourdon:  
Have to have insulin. Insulin has to be refrigerated. There are people who have tracked down the very interesting statistic that one company in Denmark produces 50% of the world supply of insulin. So, if Denmark goes down, you're going to have insulin shortages. If electricity drops out within a short period of time, the insulin loses its effectiveness. So, I mean, blind people and diabetics and a number of people who are very dependent on the infrastructure running properly really ought to be quite concerned about this.

[02:27:55] Art Bell:  
So like always, the poor, the sick, the third world nations, they're all going to be the first to suffer the most.

[02:28:05] Edward Yourdon:  
I'm afraid so. Yeah.

[02:28:06] Art Bell:  
Hello.

[02:28:06] Caller 8 (Richard):  
This is Richard from Alabama.

[02:28:09] Art Bell:  
Hi, Richard.

[02:28:10] Caller 8 (Richard):  
This kind of fits in with that. A couple of months ago, in a little town I live in, at a local housing project, on the third of the month, the mail lady was about 30 minutes late getting to the mail, and by that time, a crowd had developed around the boxes, and the crowd's response was to beat the crap out of the mail lady.

[02:28:34] Art Bell:  
What?

[02:28:34] Caller 8 (Richard):  
I think that's what you're going to see

[02:28:37] Art Bell:  
For being late with the mail.

[02:28:39] Caller 8 (Richard):  
Right, because the social security comes out on the third.

[02:28:43] Art Bell:  
Thank you. It's way out of your area of expertise, and I don't know whose area it is in. But civilization really does seem to hang by kind of a thin thread, Ed.

[02:28:56] Edward Yourdon:  
Well, that's the you know the pessimistic view, and I think we all have our pessimistic moments. There are the optimists who say that when things get rough, people pull together, as I'm sure they are in North Carolina right now to help each other out. And you know, I hope that does turn out to be the case. But we may be facing a level of problem very different and more pervasive than anything we've had to face before, and that's going to try people's patience. By the way, you're also going to find people using year 2000 as an excuse for what they're having. This is already beginning to happen as well.

[02:29:34] Art Bell:  
Yeah, I'm sure that's true. I would have got my check in the mail to you, except that my poor old computer broke down because of that nasty old Y2K problem.

[02:29:43] Edward Yourdon:  
That's already beginning to happen.

[02:29:47] Art Bell:  
Well, look, you are a real trooper to have stayed with us through the night. We could do another 25 hours on this or something, and as with Gary North, I think somewhere down the line between now and some kind of drop dead date, we're obviously going to have to have you back on the air again. But just a wonderful program. And listen, is there a lot of information on your website?

[02:30:10] Edward Yourdon:  
Yeah, there is. There's one of the things we're putting up there now are the draft versions.

[02:30:16] Art Bell:  
You're kidding.

[02:30:17] Edward Yourdon:  
We've got six or seven chapters uploaded already.

[02:30:21] Art Bell:  
Wow.

[02:30:22] Edward Yourdon:  
Track me down. You've got a link to me, I think, from your site.

[02:30:25] Art Bell:  
We do. Otherwise, what is your web address? Just give it up.

[02:30:30] Edward Yourdon:  
It's `www.yourdon.com`. Well, now my pleasure. I hope I've gotten some people alerted to something. Everybody has to realize is that all this stuff is out in the open. Get on the internet and type Y2K your search engine, and you're going to hit. That's all there.

[02:30:49] Art Bell:  
That's it. Thanks, Ed.

[02:30:50] Edward Yourdon:  
Thank you. Bye-bye.

[02:30:51] Art Bell:  
Good night, my friend. That's Ed Yourdon. To get a copy of this program, call when you can get through 1-800-917-4278. That's 1-800-917-4278. Good night.
