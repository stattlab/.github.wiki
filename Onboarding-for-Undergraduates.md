If you have any questions, do not hesitate to ask anyone at any time!

The group expectations can be found [here](Expectations-and-Policies).
Note: this is written for graduate students. Not everything applies. I want to write a version for undergraduate students.


## Other things to note:

### Meetings: 
* Weekly group meeting - usually during the afternoon on Monday's. We decide something that fits into all of our schedules though so don't worry. It is strongly encouraged to attend if you can. 
* Biweekly meetings with Antonia. Also time TBD. The two of us can meet at the same time on the alternate weeks
* CATS: Computational and Theoretical Society. Fridays @2. This is a meeting between like 7 or so groups in MatSE, CHBE, MechE, etc. You do not have to attend. If you do, the talks are usually pretty relevant to some type of computation or simulation. It is strongly encouraged to attend if you can. 
* Writing Meeting. This is a biweekly meeting at the same time as CATS but on the opposite weeks. You do not have to attend. We typically discuss some written work one of us is working on

The group office is in MSEB on the 3rd floor. You are encouraged to work in here when you are on campus and doing work. Also, it can be a handy place to store lunch in our fridge or get coffee during the day.

## Group wiki
A good go to if you have questions). We are currently migrating from wiki to github so some pages are still under construction.

https://github.com/stattlab/.github/wiki

## HOOMD-Blue
This is the software we use for the simulations. While large simulations  need to be sent to the cluster, it will be really helpful to have the software on your laptop for initial learning as well as debugging.

### Installing HOOMD
If you have a linux or mac computer, you can install the software on your computer with these instructions.
https://hoomd-blue.readthedocs.io/en/v4.7.0/installation.html

If you have a windows computer, you will need to either set up a virtual Ubuntu environment or dual boot your computer to do this. I have gone through this process and it is --doable-- but I don't want to write out all the instructions here

### Starting HOOMD
I really like the HOOMD tutorials. I would suggest following these tutorials https://hoomd-blue.readthedocs.io/en/v4.7.0/tutorial/00-Introducing-HOOMD-blue/00-index.html.

***

     Introducing HOOMD-Blue tutorial
            In this you do some basic Monte Carlo simulations. Brief history lesson. Monte Carlo was the first simulation technique and was developed during the Manhattan project.
            The idea behind Monte Carlo is that, for each iteration, you pick a random particle and move it by some distance. You check if the energy of the system is higher or lower than it was previously.
                If it is lower, you accept that move.
                If it is higher, you look at how much more energy it would cost. Randomly, you accept some of these moves. You are more likely to accept these moves if they are lower energy cost than higher energy.
            There is a lot of nuance to this method in how you select particles, and what your update step looks like.
            In this tutorial, everything is "Hard Core" meaning that if things overlap, there is infinite energy, and thus that random step to a more high energy configuration never happens
        Introducing molecular dynamics
            Here you do some MD. This is the main tool that we use. I think doing both the MC and MD tutorials lets you understand the difference between the two methods more
            In MD, the update step is time, not random. The forces
        Logging
        How-to: How to model molecular systems.

***

Once you have completed those systems, you can move onto the more complex systems with your graduate student

## Visualizing HOOMD
### Fresnel
The HOOMD tutorials use a package called Fresnel to visualize the scripts. If you follow the tutorial to the github where the jupyter notebooks live, you can access the hidden scripts to make the same visualizations they use. I would suggest skipping this and using ovito

You will also have to install this package as well.

### OVITO
Alternatively, this is the main software we use to visualize our "snapshots". It is free, download it online, and you can open your .gsd files with it

## Cluster
Antonia will put your name into the system to get cluster access. Follow the steps when you get an email from them.

## Documenting your Work
What you do is only as good as how you communicate it. 

I keep a record of my progress in powerpoint slides. I make a new set of slides for each meeting I have with Antonia, and they are a good reference for any time.

My lab mate uses a software called Notably (or something). That also works.

Try a few things. See what works for you. But make sure you are documenting what you have done somewhere.

## Classes
Sign up for a class in your department so you can get credit for the research: HTTPs[://chbe.illinois.edu/academics/undergraduate/research](https://chbe.illinois.edu/academics/undergraduate/research)

1. You don't need to do this, but I assume you might want to. 
2. Talk to Antonia about the specific number of credit hours. 
3. In future semesters, we can look into research for pay instead of research for credit.

## Papers/Texbooks
For viewing any papers, follow these instructions which allow you to pass the paywall of the journals even when you are off campus https://www.library.illinois.edu/library-technology/proxy-bookmarklet/.

### Textbooks (a decent reference, not the read cover the cover):
     If you want PDF's of these textbooks let me know.

     Allen and Tildesley: Computer Simulation of Liquids
     Rubenstein and Colby: Polymer Physics.

### Papers
When reading papers, it can be intimidating at first. Antonia has recommended the following workflow order. Read the abstract. scan at all the figures. If relevant, read the introduction. Read the results/discussion. Read the methods if relevant. Do not strive for 100% understanding, I typically aim for 80%.