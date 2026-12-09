I think I'm hoping a lot of today can be sort of demo slash

lab time and work time.

I want to get a sense of where folks feel like you're feeling

fine,

where you might want a little extra time, et cetera, and just

the basic setup. up.

We're going to finish the collaboration workflow with

GitHub and a demonstration and a kind of interactive.

And I will demonstrate regular expressions in Python.

And we'll have a chance to kind of talk back through some of the

regular expressions, if folks would like.

And then the last hour of class will be talking about static

sites, which are going to run on this Jekyll platform.

And we're going to publish them from GitHub.

So all the stuff that we've been talking about, we're going to be

implementing it really quick.

To begin this morning,

I want to take a short time to talk about open

culture and LAM open source projects.

And I will say a little bit about a couple of the articles,

summarize them, and then have an idea for a collaboration

activity. So I'll give you all a chance to

talk amongst yourselves, and get a chance to try to go a little

more in-depth on some of the couple projects that we're going

to take a look at.

So open source in libraries,

archives, and museums.

And I've gotten kind of back and forth between saying open

source, open culture.

There's like some broader umbrella concept here.

And so if you're like, are we talking about all these things,

one of these things?

I think the answer is we're talking about all of these

things. But there are some kind of

distinctions between some of the things, like open source is a

specific kind of instantiation

or a particular mobilization of this idea of openness.

So I think the whole idea of openness,

so we've got open source culture, which really, I think,

is associated with kind of software development, and

software distribution models,

and computation.

At the same time throughout the 20th century, and particularly

now,

libraries,

in particular libraries,

really value open access.

We've done a lot of work on policy, on open access, making

sure that we have resources that are freely available to use.

That's a core value, I would say, of libraries.

Archives are a little more concerned about some more

fine-grained access controls, because sometimes they have

specific legal or financial or corporate or organizational

knowledge management functions.

But even so, this idea of openness

is, I think,

very attuned to and aligns well with library values.

But we're kind of joining together at least those two

streams of idea about openness. And that's why the idea of open,

whether it's open source, open culture,

open metadata,

whatever it may be,

is the broad umbrella here.

And this week,

unlike last week when we were looking at the software world,

I want to think about what does it mean in libraries, archives,

and museums.

So I'll probably talk about LAMs a lot.

I think that's something that many of you are probably

comfortable with. It's the acronym for libraries,

archives, and museums. So it's LAMs is essentially

meant to refer to all of these cultural institutions and

organizations,

or some sociologists might call them cultural formations,

or epistemic infrastructures, or in the language of our program,

knowledge environments.

They all focus on collecting things that we think are

important for some reason to culture over time.

So sometimes you'll also hear them called collecting

institutions.

So that's the kind of broad category of what I'm referring

to when I use this acronym,

LAMs.

And I think before we talk about what software means

for these organizations,

let's just think a little bit about what are the things that

it might do.

And the idea that I'm trying to pursue here is thinking about

that concept of computational thinking, which Max Eckhard

talks about in his book.

I've been looking into what the 506 class is doing this year.

And apparently, one of the justifications for some of the

changes is that it's supposed to be about computational thinking.

So that's another broad rubric of how can we think about what

are the processes that we want to accomplish?

How can we break those down into identifiable and repeatable

generalized steps?

And how can we then maybe implement that in software or

computational environments?

So my thought here is thinking about what are the things that

we might want to do that with in LAMs?

And this is a very quick. I just kind of wrote this last

night,

so probably there are some things that I'm forgetting about

and totally just went right by. So if you think there are other

things,

please feel free to yell them out or bring it up in

discussion.

But there are some basic things about collection management.

In different types of LAM institutions, you might call it

different things. Like in a museum, you might call

an acquisition

the registration process.

Things come in, and you register that in the museum's records or

books or databases.

In libraries, it's typically called cataloging.

books come in,

you create a catalog record,

and then it's in your collections management system or

OPEC or whatever it might be.

In archives it's often called processing,

so collections come in and archivists go through and

determine what they're going to keep for permanent retention and

describe it in the record. So this is kind of the

acquisition in OAIS that might be called ingest,

right? It's a process to kind of bring it into the system.

These are typically things that are managed through software

tools.

So this is one kind of big process that we might think of

from a computational perspective.

There's also something like usage,

so managing circulation in a library,

like checking books out,

checking books in,

making sure they get put back on the shelf if you have a

closed-stack system, figuring out where to retrieve them from.

In museums and archives, typically, there's not such a

formal circulation process, but you might have need to put

things on display.

You might want to know how long things have been on display.

You might want to know where things have been loaned out.

If you have a reading room, you want to know who's getting the

boxes, et cetera, how much has they been used.

So there are a lot of functions around usage.

There's also preservation and conservation processes.

is this is probably particularly in archives and museums, but

libraries also have issues with books being used, right? Then

you have to be able to track the cover is torn, or somebody

ripped the cover off,

or it got stuck in the return slot.

For museum objects,

tracking condition,

what kind of conservation actions have been performed,

et cetera, things like that.

And display. OK, so how do you make things

available to the public?

So that might be like a museum exhibit, but it might also be a

digital exhibit or a presentation.

So all of these different functions are really things that

might be managed through software.

And I would suggest that for most of these processes in LAMs,

this really relies on resource metadata.

So in a library,

you'll typically have a centralized or a core set of

software services

that manage these functions.

To a somewhat lesser extent, I think, again,

highly generalized here,

museums and archives also use systems to manage these.

They might not be quite as integrated.

But what does this look like in libraries?

You may hear about the ILS.

The current kind of more common term to refer to the sort of

suite of software services is an LSP.

That means Library Services Platform.

We're going to be looking at Folio,

which is,

it markets itself as a library service platform.

So you might hear both of these are kind of, to some extent,

interchangeable.

The architectures of the systems are slightly different, though.

But the idea is you have a system that's managing probably

in the back end at least one big database, probably multiple

databases, and that manages all of these different processes

that are running.

So you know where things are, you know if things are checked

in or checked out,

you know if things need to go to preservation in libraries,

typically this also manages not just like acquisitions, but it

might manage things like requisitions

and things like managing invoicing for purchases and

things like that,

deaccessioning even, et cetera. So we're going to be looking at

folio,

which is an LSP system.

The major difference I mentioned is kind of architectural.

We'll be talking more about system architectures throughout

the term.

But the basic idea is an ILS is like one big software.

So if you were at the University of Michigan Library And you went

to like EBSCO or Clarivate or Gale or

Alma. I'm trying to remember.

There's like three big companies.

There's like the big library tech companies.

And you might buy their system to do everything.

It's kind of all in one.

It probably does have different tools, but they're all kind of

integrated.

So the idea was that you have kind of like a central data

store. Essentially, that's your catalog

data. And that runs all of these other

things.

And these do still exist.

They're often proprietary systems, and they manage

everything.

The current kind of more modernized architecture, if

you will, is library service platform, which is essentially a

bunch of different applications that interact with each other.

And that's what Folio is. So essentially,

Folio provides an open source body of code that manages these

databases. And then you can build apps or

systems that interact with it.

They interact through APIs, which we're going to be talking

about from the public viewpoint.

And they could also be systems talking to one another.

That's usually what's happening in a library context.

They could be AI agents doing different things.

And so there's a lot of different things happening in

this environment. But essentially, this idea of

modularity and interconnection

and data flowing back and forth between different systems

is a more current idea in software.

It aligns somewhat to the Unix principles.

I think I mentioned those in 6.6.7.

And that's sort of what modern library systems look like.

It should be in this slide deck, but I forgot to put it in.

It was stuck in a different week.

I will find it during the discussion block, and we'll come

back to that.

However, what it shows is what all the different systems

essentially are kind of running in the background, even though

you see still with an LSP a kind of integrated

portal to access things.

In museums,

some of the systems

that are most widely used are TMS or EMU.

TMS is the museum system.

I believe, as I recall, it was developed at Smithsonian,

And it is also used by other museums now.

And EMU is e-museum.

And they both kind of manage some of these processes with a

little bit more attention toward museum processes.

A lot of the museums at University of Michigan use a

software called Collective Access.

And so there are various different systems ones places

might use. In archives,

University of Michigan is using a system called archive space to

manage its finding aid materials.

So you can search through that. But there are a couple of other

systems that are sort of overlaid on the top to sort of

provide a more unified search.

One is called Arclight. That provides the kind of search

layer.

And I forget what the system that Bentley uses to manage

circulation is called, but when you ask for a box.

Aeon. Aeon, thank you.

Yes.

All right,

you all know. But so when you go and look at

the finding aids and you're like, I want that box, you're

using that system.

So to some extent, there are open source options in all of

these different types of systems.

And there are also proprietary or commercially vended options.

We'll also talk about one kind of major distinction that's

really sort of happened in the last 20 years or so, which is

sort of on premises versus off premises, or, in other words,

like locally run versus cloud provisioned.

So most of these systems can run in either kind of situation.

But usually, these days,

libraries have been kind of moving toward cloud-supported

systems, right? So that means you don't have to maintain all

of the servers or mainframe computers to run these.

You essentially purchase computing services is from a

provider that might be a company like Cengage,

or it might be EBSCO,

or you might get it directly from Amazon or Google and just

run an open source system in their services.

So those are some of the things that we might think about

software doing in libraries. We're going to see a couple of

specific systems,

and I'm going to give you all a chance to talk through and look

more closely at some of these systems.

Before we do that, just a little summary of the free and open

source software and libraries article.

There are two articles, one was by Palmer and Choi, and it's

about 15 years old.

And Choi updated it a few years ago,

so this is a graph from that updated article.

And what they did was try to use a citation analysis to see what

people were writing about in open source software and where

it was appearing in libraries.

And so you can see this is the graph of citations.

And so it doesn't necessarily mean this is the open source

softwares themselves. It's what people are publishing

about them.

And they kind of suggested there was this peak in around 2010,

and that it seems like there is a general trend away from open

source software.

Now, I don't know that the publication environment is

necessarily the best indicator,

But it does give you an idea that there might be some waning

attention.

I actually think if they updated it for the last five years, we

might see a little bit of an uptick, because systems like

Folio

have become much more widely used and widely supported.

The Fedora project, which is a sort of open source a digital

preservation storage system also kind of went through a low

point, I think, around the mid-20-teens

and has since been re-architected and developed.

And people seem to think the new version is good and feel good

about Fedora again.

So I think as systems change,

this might wax and wane a little bit.

In any case,

we see a big attention to free and open source software in

libraries, certainly for the first decade of the 21st

century.

I think this is,

let me see here,

there were two slides that I had and I deleted one because I

thought it was the old article, so I think this is the newer

article.

So they surveyed They did over 100 articles.

They noted that peak in about 2010.

They also note that the Code for Lib journal is one of the most

prolific publishers in this space.

Now, I would point out one reason that it might,

well, I would suggest Code for Lib might be oversampled.

One reason is it's open source.

I've actually done some searches in Claude recently about digital

library systems, and you get a lot of citations to Code for

Lib. It's highly mentioned.

And I think one reason is the Code for Lib organization

highly values radical openness.

Everything should be open. All of their websites are

designed in GitHub and in a collective process.

Their conference is set up in the same way.

We hosted the conference here in Ann Arbor a few years ago.

And it's kind of that some of the folks that are really

involved in it and have been for a long time describe themselves

as an anarchist collective. right? Like, they don't want

hierarchy,

they don't want a centralized organizational structure, it's

just like folks collaborating to do cool things with technology

for libraries.

So I think that might suggest Code4Lib is a little bit

oversampled,

although they were using things like Web of Science, so that

should be indexing all of the other major journals and kind of

electronic resources, but who knows?

Another thing that actually happened around 2018 is that

there was,

I thought, a pretty major journal called DLib.

And it was also open source. It was published on the web.

It had come up in the 90s. And you can still go to the DLib

website. But they basically were like,

we're going to decommission the journal.

The articles are going to stay up.

It looked a little bit dated by the time they did that.

And they just decided, rather than kind of retooling, like its

digital library moment had passed.

But we see things like that that might also influence this

downward curve.

So just a few more points about this survey that they did.

Their primary focus was on open source solutions for repository

software and ILS solutions,

not so much on other types of software, which again, if you're

following this ILS kind of architecture, you might be

focused more on apps rather than kind of big system-wide

solutions,

things that do a thing well locally in the process that you

need.

So again, they were talking about things like Fedora,

DSpace,

which is the software that runs institutional repositories like

Deep Blue.

So they were focused on particular types of software.

There was a high prevalence of case studies.

And it's largely focused in activity at research libraries.

So I forget what the current number of folks working kind of

in the IT services in the library here are, but it's quite

a lot.

So like 40, 50 people working in the development side of things

at the library.

And they're running a very big project and systems for a big

organization. But what I think this suggests

is that the largest support for kind of like providing people a

steady day job working in this kind of environment are really

at research libraries.

In 2013 they said it was about 40% of the articles seemed to

represent work coming from research libraries, by 2023 it

was 60% or more.

And so I think one thing that suggests is that And thinking

back to that open source initiative definition

and the focus on licensing,

the big organizations that are making this possible have become

even more important to libraries.

Are there any other things that surprise folks about the article

or any other questions or things to note?

I'm going to take some time to ask you all to sort of look at

that open source definition in a couple of these projects in a

minute. But Friday morning is not the

greatest time for real open-ended questions.

What is your deep,

hot take on open source software in libraries?

OK,

so there's a broader conversation.

This goes back to the point I was making earlier.

Open is a kind of broad umbrella.

We have open access, open heritage,

open data, open metadata, and all kinds of other open things

that we value in libraries.

Some of these run the syllabus.

And this is an old post at this point.

But this It's FOSS website published this,

like, what were the seven best open or most widely used, I

think.

I don't know exactly what they mean by best.

open source library management software systems.

And it's interesting here.

You don't actually see any of the ones that I would consider

to be major systems now.

These are big systems that have been around for a while.

Like Coha and Evergreen are basically ILS or OPAC systems

that are open source.

They're relatively easy to run.

Something like Folio is a huge system.

It is open source, but you can't really

run it on your laptop. right like it's it's a heavy

kind of resource intensive system so like some of these I

think where they're saying these are the best are probably the

ones that are most widely used because a lot of smaller

libraries or archives or organizations have downloaded

them and instituted them but I don't know if they've done an

update to this post but it's interesting to see like the

things that we're talking about and that I think are like I'm

are currently hearing about at open source conferences.

I went to this Open Library Foundation conference at the end

of August.

None of these systems are really mentioned,

even though I think they're all still available.

So discussion time.

We'll take maybe 15 minutes to

dig a little bit deeper into the free and open source software

question. And so there is a activity slide

deck, which you should have access to.

It's linked in Canvas. It's linked here as well.

So there is one of these tables.

So I was thinking, folks can kind of work in groups by table.

Just do Control-D. If you're on this, it'll create

a copy of the slide.

So everybody,

each table should make your own copy so you can kind of work as

a group.

Or you can right-click also and just say Duplicate.

I love keyboard shortcuts. You should too.

They are just great.

They're the best.

So the idea here is take one of these projects,

folio,

and you'll notice also in the syllabus,

let's go back to that, I'll just link there,

there is a link to the folio

project in the syllabus.

Where are we?

Here we are.

So if I scroll down to this week,

duh-duh-duh-duh-duh-duh.

OK.

So there's this link here,

the history of the Folio project.

This will take you to their wiki.

And you can look here, and you'll see information on the

left about Folio. That's where I would start for

this.

There's also archive space.

That one, I didn't put a link in.

I will in future years. But you should be able to find

archive space.

You can Google for it. It's maintained by a company

called Lyrasis and Omeka.

And so Omeka, there is a link to Omeka's project site here.

So Omeka looks like this.

So take about 10 minutes just in your tables

and work through some of these criteria.

Remember,

I talked last week about the open source definition.

I think there's 10 criteria.

You don't have to answer each one.

I tried to sort of summarize. But what you're looking for is,

where's the source code? Can you find the source code?

If you wanted to download it,

like, and I would say up front, like, don't try to download

Folio.

It's really big.

And you won't be able to run it. And it's like, that won't be

fun.

But see if you can find Folio's source code.

Same deal with archive space. Same deal with Omeka S.

What's the license?

And so for some of these, like,

you'll notice with Folio,

oh, hey, there's a license tab there.

So you don't have to find the source code and then find the

license attached to it. You'll find information here in

there about pages.

And so what is the license? If you can find a link, that's

great.

Or you want to put in the notes.

Is there documentation?

That's a really big deal for open source software.

Just putting up source code could also be sending you on a

total wild goose chase if you're like, here's this cool thing.

Good luck.

No instructions.

So are there design documents? And I think part,

yeah, so look for those.

And how is it supported?

Is there an organization that's supporting it? And so remember,

OSI, Open Source Initiative, is really big on creating licenses,

providing organizational structure that can support this.

So find if there's an organization,

where does the money really come from?

Just because there's a nonprofit that runs it doesn't mean that's

where the money is necessarily.

Also think about,

and I think this kind of fits in this organizational thing, if

you can find out, like,

how many people contribute to the source code?

Is it possible? Like, on GitHub you can see sometimes if they

post it on GitHub. I don't know if this is easily

answerable for folio.

And how many times does it get updated, right? That's another

big indicator of health for an open source project.

Like, if it's been up there for ten years

there might be some security issues if you download it.

Question? I think our version has support funds at the bottom,

too.

I might have, yeah. I probably was like, OK, yeah.

So you can separate that out. So I separated that last line

out. But that would be,

would that be the? So this would be the question about who's

updating it, how often, and where does the funding come

from. OK.

OK, so take about 10 minutes.

We'll do a little recap and then a break.

I'm going to be looking at this too and walking around.

And yeah, if you want to collaborate,

that's great.

Let's just take a quick, kind of like, five minutes or so to

review, and then we're going to do a break.

OK.

So it sounds like I was just going around your different

groups. It sounds like a lot of folks

did archive space.

So can just show of hands, who was talking about archive space?

Oh, wow.

OK, so this is like 3 quarters of the group.

Folio?

OK.

And Omeka?

All right, so one group did Omeka.

One group did Folio.

Everyone else did archive space. So cool.

Cool.

That's fine.

So why don't I,

I'm going to put you on the spot.

Sorry, since they're like Folio and Omeka, they're only one.

So you guys are a little more on the spot.

Tell us about Folio.

Does anybody want to summarize or just kind of tell us what you

found?

We could not stop exploring there.

They have a wiki with all this information linked about.

You started here, I am assuming? Yeah.

And then at the top,

Project Wiki has a ton of

documentation about who they have working groups,

and who worked on what project,

the funding page,

all that information that we're looking for.

Yeah, they have these councils you can be involved with if

you're a member organization.

Cool.

So tons of stuff, right?

Yeah, we didn't even take that many notes this week, so this

can be all the different things. Yeah, what about the source code

and kind of maintenance question?

Did you?

So the source code is actually all in one GitHub repository,

and it goes through different modules for setup.

And it's pretty open in terms of how you can set it up, but

there's a ton of information,

all of the app.

Here we are.

Yeah. And notice,

so this is their organization page,

right? And then every one of these is a different repo,

right? So there's tons of different things that are

happening here. I think there is one main one,

but there are all these different apps or capacities and

things that people have been building up.

Yeah,

mm-hmm, yeah.

Cloud hostable, app store based. It sounds a little bit like

marketing speak to me.

OK.

License.

Got Apache 2 license.

Yeah, the wiki,

it's really,

I would say it seems highly supported.

What do you all feel like?

Overdocumented.

If that's possible.

OK, and how about the organization?

And we're associated with the Library Foundation.

Yep.

And I didn't provide you this information.

But I do think if you look closely, you'll notice a lot of

the money comes from a company called EBSCO, which is a big

information services provider for libraries.

So there's a

relationship,

kind of.

But it is a nonprofit. It has its own board.

It has its own directors. It has some monies.

There's other projects that are involved with it, too.

But that's the main thing that Open Library Foundation does.

OK, great. Thanks,

guys.

How about our Omeka group?

We're slide four.

OK,

thank you. It's right there.

So hooray.

So we were kind of digging for the source code, and they have

a really robust Omeka-esque developer documentation page

that has a lot of great information about API and

various concepts and theme and module development.

We found code style.

I don't know.

We were kind of like, well, it's kind of cool.

Because there are varieties into how open about a different

source code you could be, especially since there are

multiple versions of Omeka S, including like Omeka Classic,

which does still have some degree of support and

documentation.

So with something this complicated and where their goal

with this is not necessarily to have people make their own Omeka

S,

they're going to have a different way of documenting the

source code that makes sense for the way that it's used.

Yeah.

And they don't describe it in the same kind of app

kind of language as Folio, but kind of what's happening here is

similar, I think.

Is that what you guys felt? Because you've got like the kind

of core emeka files,

you can make it work, but then you want to develop new modules,

new themes,

like they're not apps exactly,

but kind of. Like it does make sense that it

is more of a style guide. It is also kind of in line with

the network of nonprofits that it's really in universities that

it's implicated within because it's a lot of digital humanities

initiatives including some of their funding coming from or

came from the National Endowment for the Humanities Digital

Humanities Office and kind of these different humanitarian

like the humanities are good type of organizations yeah I

also thought it was really interesting that they were under

the financial the fiscal stewardship of Digital Scholar

because one of the other projects that Digital Scholar

funds is Zotero

Which is really common as more of a like individual level

organizing research project

But these like fundings the stewardship like aspect of it

probably is informing kind of the way they talk about the code

documentation

And they've got a couple other things in there, too.

Yeah, that's exactly right.

And interestingly,

this digital scholar organization

split off from the Rosenzweig Center at George Mason.

So unlike EBSCO, which is a commercial company that's been

providing information services for libraries for probably 100

years, I can't remember how old it is, like this came out of

academia,

so it is much more connected to those digital humanities

communities.

Yeah.

And it has a new public license,

so different license but it does make it open source.

I think there,

did you find any like GitHub repos of the like core source or

it must be there somewhere but I don't know exactly.

Yeah, I found a GitHub repo for debugging and finding errors and

stuff, but I was still kind of trying to dig to find the code.

I don't know exactly how it's set up these days.

The programmers and developers used to work for George Mason.

They probably work for Digital Scholar now.

But there is at least one main developer who I met at a few

things in DC.

And I think he was kind of responsible for most to that

core Omeka code,

but then other people can kind of commit different features or

things like that.

And anybody can really create a module if you so desire.

Cool, thanks.

And how about archive space?

Everybody else did archive space.

So it looks like folks found the source code.

And there are some good notes. What was the license?

It's an educational license.

OK, educational community license, all right.

And how about documentation?

I saw folks looking through.

Yeah?

It's really good.

It's really well documented.

However,

honestly, they could just have their GitHub.

And it would probably be easier because a lot of the links on

their website would go to their GitHub and not to the

information.

So the website's archivespace.org,

and then it's linking back to probably one of these,

yeah,

mm-hmm, good point.

How is it organized?

Yeah,

Lyrasis.

Yep,

mm-hmm,

and Lyrasis also manages some other things like DSpace,

Fedora.

Actually,

what's Vivo? I'm not even sure what Vivo is,

but do you use it?

No.

Deep Blue runs on this DSpace software.

So DSpace was a software that was developed probably about 25

years ago at MIT to run their digital repository.

So like that's a kind of a thing to remember like so some of

these are systems, right? So I could set up my own site that

runs on Omeka, but all the content is essentially mine.

But that's the code that's running the site.

So similarly, if we go to Deep Blue,

I can remember.

Oh,

now there's so many of them.

But Deep Blue documents,

at least.

I think Deep Blue data might be Dataverse, but I don't recall

for sure. OK,

this is DSpace.

OK, and yeah, so if you go down to the very bottom, you'll see

built with DSpace.

So it's the sort of like control, the code that controls

this whole repository system. But of course, all the PDFs and

articles and stuff that people upload into Deep Blue is unique

to Michigan's Deep Blue.

Well,

Deep Blue is Michigan's DSpace, let's say, yeah.

And the more that you kind of deal with or explore these

different projects,

you'll start to notice things that are like, oh, I bet this is

a DSpace site or this is running on Omeka.

Because you can do quite a lot of configuration.

I don't think other,

not all DSpace repositories have this font configuration.

They don't have the blue Block M branding,

et cetera. But every DSpace has communities

and collections. Those are the two main

categories it uses.

So communities are the different types of organizational units,

and collections are the topical units.

So if you see communities and collections, it's usually like,

oh, yeah,

that's probably DSpace.

So you'll notice certain things like that.

Sorry, got off track there, but that's a great question.

Fedora is kind of an underlying storage management and platform.

Also, oh, yeah.

So this has a different structure for funding,

archive space.

Can somebody tell us?

What did you make of the organizational support

structure,

the funding structure?

Yeah?

It's not funding,

but I found on some of their documentation that there are

full-time staff that work on the,

yeah, so it's like anybody can contribute but it doesn't matter

yeah anybody can contribute I just can't quite read it but

basically they have especially large-scale contributions they

do have like project managers to do it and they have

documentation specific for like what if you want to be someone

who contributes to the larger project what what it looks what

the process of like revising those changes and approving them

looks like so in terms of support it's like it's

definitely like an open-source support with a full-time

likely small but still profit management staff to maintain

yeah I don't know how many staff but yeah that's correct and I

think all of those staff work for lyricists like the ones who

are devoting full full development time and or

marketing or education time they work for lyricists.

I also saw that since there is a

section in

GitHub where you can't do much contributing,

and that you can use the instructions for contributing.

So if you have a documentation for what you want to contribute,

you're on the side of that.

Yeah, and we're going to work through the collaboration

workflow in GitHub. So in theory,

any of you could actually push something to the repository and

say,

hey, I'm correcting a typo.

I've got this idea.

Probably with a project that's as developed as this, it's a

little more formal. But in theory, anybody can do

that.

You can see up here,

we'll see this a little bit more as we use GitHub more, but

there's this pull requests

menu.

And these are things that people have essentially he tried to

push to the repo.

This one was just opened two minutes ago

by this developer coder, whoever that is.

And you can see it's kind of explaining.

There's a Jira instance, which is tracking tickets.

So this is probably the Jira ticket number.

And then saying what's happening,

they have a little template.

It doesn't look like he really has explained what it is.

So these projects would essentially be structured so

that one or two people have the ability to accept changes that

are proposed.

In theory, with GitHub,

anybody who has a GitHub,

you may not even need a GitHub account, actually.

You can just push changes. But they aren't automatically

added.

And you can see here the contributors over here.

It says there's 108.

If you click on this, you can usually see how much Different

people have contributed.

This person who was contributing this morning looks like has made

a lot of commits.

So commits would be when you've saved and documented your change

and pushed it. That's one commit.

So 68 is a decent number.

Somebody is using a coding assistant.

You can see Claude in here.

But notice, a lot of people are like one or two commits.

So remember that graph we were looking at last time?

And it's a kind of logarithmic scale.

A few people are doing most of the work, and then there's the

long tail.

So we do see that in here, too.

So I don't know if this contributor,

or who this is,



works for Lyricist? It says he's in Berlin, so I don't know.

But he's very serious looking,

though.

Anyway, that's how you can see how many people are

contributing, how often it's updated, et cetera.

Yeah?

This might not be the right question to ask exactly, but

with adding contributors to an open source project like this,

what is to stop somebody from just making changes that would

be devastating to the code?

Well,

it's that kind of structure. of so there are permissions

involved so not I there's probably a way that we could

look at this the cuff I don't remember where it is but only

some people will have permission to say approve this change right

so in theory we could go in here and make a pull request which

means we've made we've downloaded it made some changes

and uploaded it back to them that doesn't automatically get

merged in it waits in this queue of pull requests.

So we would see what's happening here.

And then whoever has that permission to approve those

changes, it would be like the project manager or product

manager or however you've structured the project,

would then have the capability to say, OK, this is ready to

pull into the main software.

We probably can also see different branches.

So there can be different code sort of like people might be

working on different features or something at the same time.

You can usually see this in this branching function.

We won't use that too often,

but it's a more advanced use of Git.

Essentially if you wanted to make a change,

you push it to the repository, it becomes a new branch in most

cases, and then it will sit here and wait for someone who can

approve it.

And you can see these ones that begin A and W and then a number,

those are probably associated with these JIRA tickets that are

in their JIRA instance.

And so there's probably like you know a person or team working on

like these are features we want to develop and so they might be

working in this branch. And so if you click on these you

can actually see there would be different changes and it'll say

this is one commit ahead,

389 commits behind.

So basically, someone has made one new change, and it hasn't

been added into the main software yet.

The central branch is usually called main.

In this case, they have master, which is an old that was the old

default.

Typically,

you would rename it to main if it doesn't do that

automatically.

That's old terminology that the community decided was very

outdated and colonial and racist.

But you still see it in a lot of repositories that have been

there for a while.

It is not that difficult to change.

But in a project like this, where you have people who have

probably got development work going on all over many different

countries, et cetera, it may be just prudent to not make a

change like that at the kind of fundamental level.

But yeah, so great question.

I mean, I don't know if it completely answers your

question, but essentially, it's not just like all of this code

all of a sudden gets kind of merged in.

There are kind of different permissions, and people are

tracking that.

The other thing that's nice about Git or systems like Git

with version tracking,

theoretically,

should that happen,

like someone uploads code that breaks the project, whether it's

on purpose or by accident,

you should be able to roll it back to the change before that

happened. So that's one of the purposes of

a version tracking software, is that you can go back to one that

worked,

or you can have different versions or branches working.

So yeah, great question. And we'll be seeing related

issues as we're working through GitHub.

Cool, well,

thanks all. I hope that gives you a little

bit of an idea of some of the different things that are

happening in some library open source softwares.

I want to walk through static sites,

and we are going to be using static sites.

And so your homework for the week is going to be that GitHub

activity, but the planned homework for the week is static

sites. So what I want you all to be

doing is setting up a site using this platform called Jekyll.

And I'm going to kind of give you an overview of what it does

and how the site is going to look.

And then I'm going to give you some instructions for how to set

that up on your own. And I want you to do that on

your own time, because otherwise,

we'll all kind of work through it at different speeds.

I will be available for tech support or questions,

or you can post them on the Slack channel.

The Jekyll tool uses a software or a programming language called

Ruby,

which is also an open source language, but it's not one that

we go into in great depth or that you use in other classes,

so sometimes there's just a little bit of configuration

stuff that we'll have to work through.

But the basic thing that we're doing here is running a

system called a static site.

So a static site generator is what Jekyll is and it makes all

of the stuff happen to publish your site to the web using HTML.

And it uses text input in Markdown, which is plain text,

to generate static pages.

So instead of a website like we're going to be setting up

later with Omeka,

where there's a database in the background, and when you open a

new page, it consults the database and puts the

information from the database where it needs to go in the

display,

This architecture just creates all the HTML pages when you run

it, and so you then publish that to your GitHub site, and when

you look at the sites you're just looking at that HTML.

That's why it's called static.

It's not a dynamic web page like a PHP-based Omeka

site, which is consulting the database.

It is dynamic at the moment of generation, but after that all

the HTML is already there. So there's nothing that's

changing.

Once pages are generated, they don't require further backend

operations.

So there's fewer databases involved, and the server isn't

operating. One of the things that people

like static sites for is that they're real quick.

They don't have database calls. You just display the HTML page.

And it's great for situations where content intent isn't

changing very quickly.

There could be other components that you build in, like some

components are static sites, some are not.

But for a collections website, this actually works really well.

It's easy to bring in data sets, like from a CSV or other

formats.

We're going to be working with CSV.

People do sometimes call this the JAM stack.

So last week, we talked about LAMP.

That's another stack.

JAMstack is JavaScript and API is in mark up or mark down.

And the static site architecture is generally emphasizing this

pre-rendering step,

right? So when you call the web page, the server isn't doing

anything. It's just saying, here's your

HTML file.

That's why it's faster.

And it's pre-rendered in that we're going to be creating it.

When you run Jekyll, it renders or creates all the HTML pages

and makes them available.

So this is how it works, essentially, for us.

This stuff at the left is going to be what Jekyll is doing.

And what we're going to mainly be doing is

working

with these text files.

We're going to be,

I mean, I don't know if they're ever really happening,

but I like to dream.

So text files are what we're going to be working with.

These are going to be generated basically in a markdown

language. We'll see what that looks like

in a minute.

And then there's also going to be data that we provide in CSV

and JSON. Jekyll takes all this stuff and

runs it through its program and generates all the HTML,

right? So it creates pages,

templates that we want,

styles that we want, and makes it look nice.

And then the server just displays the HTML.

These are a few things about Jekyll.

It runs in Ruby.

It has a bunch of files that are kind of already pre-configured.

And we're going to see what structure that's going to look

like. What we're going to be dealing

with are the content files.

So we're going to be writing Markdown that it will change

into HTML.

We'll be providing data in a CSV or JSON file.

And it is designed for blogs. So you'll see a lot of

terminology about posts and pages.

So posts would be like a new blog post.

But we're going to be using it for just any kind of customized

content.

There is site-wide configuration in a file called underscore

config dot YML.

YML is a very basic markdown language that provides key

value metadata.

We'll see what that looks like. We just type the data in there,

you create what the names of the keys are, and then you provide

the data.

Most of it's already pre-configured by Jekyll, so So

you'll get it's pre-generated.

And then it also provides some support for templating, which

means that you can basically say,

here's a page for a personal profile.

And then you have a list of all of the people in the group.

And it will display them in the same way for each one.

There is a templating language called Liquid that we can use.

We're not going to be working with templates much because

they're all provided already by Collection Builder, but you will

see that.

It also supports something called includes,

which are basically HTML snippets.

So you can put that together, and it'll just

insert it at certain points wherever you ask it to.

We're not going to be working with the templating features too

much. But we will be adding a few

things in configuration.

Most of what we're going to be doing is the content.

So when you start and use Jekyll and everything is running,

there's a command Jekyll build,

and that's going to build a site structure.

And it's basically going to look like this.

So there's going to be a data,

underscore data.

Right.

Does this not have a battery or what?

Okay, so we've got data.

We're going to use this when we get to collection builder for

our collection data.

So we're going to have a big spreadsheet of all the things in

the collection, and it's going to use that to generate the item

pages.

There is also maybe menus in here.

There is other potential data.

There is an underscore includes

that has things like different elements of the page, like

footer, header.

You can add more and use them yourself as well.

We won't be using it too much for our projects.

There's layouts.

That provides different layouts that uses that liquid

templating.

Most of that we're also not going to deal with too much.

It will also generate a drafts folder,

underscore drafts.

We don't have to worry about that too much as well.

We're not going to be using it for drafting posts for a blog.

This is the default structure that it will create.

Underscore posts is where you can create pages that are

updating based on dates, usually.

So the file names usually start with an ISO formatted date,

title,

and then .md.

The underscore site file is where it's going to put all the

HTML pages that it generates.

We won't be looking in that very much.

And we'll actually be using git ignore to tell it, like,

don't even track these pages, because every time you ask it to

update, it's going to create new pages.

There will be an underscore SAS.

This is styling information, or CSS.

And again, we won't have to deal with that too much.

Most of this is pre-provided.

And then there's assets.

This is where we can put files.

We may,

we will be adding things there if you want to add thumbnails or

extra components for your collection.

That's where you put it.

The config file,

we'll look at that. And then index.html

is just your basic page.

So if you've done any work on the web,

you may know index is usually what you name the main file for

a website,

right? So if you go to umich.edu,

like probably somewhere on the server, at one time there was an

index.html file, and that's what it

automatically loads.

You can change that behavior,

but it's a kind of standard practice now to just create an

index file as the main page. So index.html

will be created.

All the content that we're creating should be in CSV or MD

Markdown.

Yeah,

generally leave the underscore site alone.

OK,

config.

All right, this is what the markdown that we're using is

going to look like at the left.

Markdown is relatively basic, kind of plain

text language.

One special thing to note about the way we're going to use it in

Jekyll is that you have to have sort of what we would call page

metadata for each page.

It has to be gated by these three hyphen lines,

right? So every time that you create a file that you want to

be displaying, say, as a post,

you start three hyphens.

Usually, you can start with title,

colon, and then just give it whatever title

you want it to have. And then close that with another

three hyphen line.

If you just have a plain Markdown file, it doesn't do

anything.

Jekyll isn't going to recognize it as something you want to be

published in the site.

The rest of this is basic usage of Markdown.

So we'll be looking at this a little bit this week.

You can have different levels of headings.

So heading one is your top level, heading two, three, four,

five, six, et cetera. You define different levels of

headings by the numbers of pound symbols

or hashtags.

So heading one is just like that, h1.

And then heading two is two,

heading three,

et cetera. You just add them in there.

Paragraphs, you can have them on a single line.

It's like a block format letter style.

They will be displayed as paragraphs.

You can create lists by starting things with hyphen,

like hyphen item one, hyphen item two, et cetera, will be an

unordered list.

And then this is links.

The square brackets are what the display text is.

And in the parentheses are where the destination of the link is.

So Jekyll will use formatting like this in Markdown to create

fully formed HTML, which will then be able to display in a

browser.

And that's what we basically see here.

So you don't have to worry about any of the angle brackets.

It does all of that for you.

You can also compose in HTML if that's something that you like.

And Jekyll will just publish it as HTML.

So this gated content on each page is front matter.

It provides all the information about your page.

For us, mostly it'll be things like title and date.

The basic pattern here is key colon value.

It's just plain text, you just write it out in a plain text

file.

One nice thing about Jekyll is that it'll give you a little

template in that drafts folder, so you can usually start with a

template.

You don't have to create everything.

The convention for titling new posts is this year, month, day

in ISO format and all you need to do is write the content

essentially give it a little bit of metadata and then write the

content.

So when you get pages generated this is what they may look like

after you run Jekyll it publishes them and they will

look like ML.

We'll go through kind of local development next week.

I pointed this out already. We're building up to building

our own sites in Collection Builder.

But for now, for this week,

you're I didn't update that second bullet point.

You've already used open source software.

Cool.

And now we're going to be actually kind of using a much

more fully formed workflow. So you're going to be working on

publishing your own Jekyll site.

Jekyll creates all those template content for you.

So the challenge is going to be getting Ruby up and running and

ready to go.

It's not that difficult, but sometimes there's a few

configuration issues, just like we were encountering with Python

and regular expressions.

Again,

use your reserves of tenacity and exploratory spirit.

And the second challenge, I think, will be getting GitHub

pages to publish your site.

So we'll see.

I'm going to send out instructions for that.

They're all listed in the syllabus as well.

Here we are.

I thought they were there.

Ah, this is it. Yes,

here they are.

So there is information here about Jekyll, what it is, how to

install Jekyll. This is from the Jekyll project.

This is their documentation.

It's generally up to date. They have information for each

different type of operating

system that you might be using.

And then there's information about creating GitHub pages.

So I think based on where we got with GitHub, I'm going to think

about how far it's reasonable to expect we get.

But I think for the homework for this week is basically setting

up your GitHub site, at least locally.

And then I'll point you to the instructions for how to publish

it on GitHub.

But if you don't have a publishing GitHub site through

GitHub pages,

there's a few more GitHub things that we haven't worked through

yet.

Probably that's not the ultimate goal for the week's homework.

But you should have Jekyll up and running and should be able

to get a site going on your local computer.
