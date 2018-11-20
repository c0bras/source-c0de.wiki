oct0ber 2017, source-code #1

“_With software there are only two possibilites: either the users control the program or the program controls the users._” 

― Richard Stallman, the 'creator' of Open Source

This month I'm going to talk to you about a very known programming loop: a while loop.
A while loop is a control flow statement that continues to run while it's parameter condition is true.
Let's see the following example:

    hungry = true;
    while(hungry)
    {
        eat(); // After running what's inside, if the condition is still true, it runs it again
    }

In this C-like pseudo-code, we can see that the condition hungry is equal to true, and because of this our while will run and run, until "hungry" isn't true anymore.
To really get into the case when we're hungry, and to leave our code complete, we should stop eating when we're not hungry right?

Well, let's program that functionality. Let's take the case where I'm hungry and I stop eating as soon as I'm not hungry anymore.
Now, I usually stop being hungry after eating exactly 5 cookies, so only then I should stop eating.

    cookies_eaten = 0;      // In the beginning, I haven't eaten yet
    hungry = true;      // and because of that, I'm hungry

    while(hungry)
    {
        cookies_eaten = cookies_eaten + 1;      // This line makes me eat ONE cookie
        if(cookies_eaten == 5)
        {
            hungry = false;     // After eating 5 cookies, I stopped being hungry!
        }
    }

It's amazing how things about life can be written in code. As a matter of fact, our own everyday life routine is a while loop.
But with a different condition: an always true condition, because it happens every day.

(Or with the condition 'living', but that's assuming we won't live forever.)

So let's try it out! Let's make the code that runs every day of our lives.
Of course, this won't be a fixed code, because we don't always do the same stuff every day (or do we?).

Open up a text editor and join me in typing it out.
Let's narrow down what's on our while(true) loop, on our never-ending infinite loop.

First of all, we got the code that makes us sleep (I think this one's on everyone's code):

    while(true)
    {
        sleep();
    }

That's how the day begins. We're sleeping in the beginning of the day (even though we all aren't sleeping at midnight, shush).

What more do we do while our day is running?
We'll eventually all eat and most of us go check social media for an update on our lives (because our lives are online now), so that's something to add:

    while(true)
    {
        sleep();
        check_social_media();       // This comes first than eating to a lot of people
        eat();
    }

Am I getting close to your routine? Am I close to 'the universal loop'?
To the loop that runs everyone's day?

Continuing.

Most of us have the work() function, where we're working for others.
Maybe it's your job, your course, or even school.

We can't also forget about the addictions and bad habits that we all have.
Either it's overspending, gambling, smoking, drinking, procrastinating or other, we all have that one or other bad habit that we're trying to get rid of.

    while(true)
    {
        sleep();
        check_social_media();
        eat();
        work();
        bad_habits();
    }

And I think it's done.
I think '_the universal loop_' is complete.
This sums up stuff everyone does in their everyday lives.

Finally, we can now add in **OUR** uniqueness, with the function(s) that differentiate us from all the others.
Only when your day's loop has those special function(s) you can call it a great day.
Without it, we're all equal and slaves of the same damn loop.

    while(true)
    {
        sleep();
        check_social_media();
        eat();
        work();
        bad_habits();
        // Add here your own functions that make your day!
    }

If we all live the same routine every day, then how is the world supposed to evolve? 
It won't. It would just stay the same forever without any evolution.
And that just can't happen.

We won't let that happen...right?
We won't keep the world from possibly evolving into something better.

We need to prepare ourselves to break free from this infinite loop.
We need to modify the way we're taking our lives, all by itself.

So starting with ourselves, let's begin modeling our plan to change the world.
Right now, OUR world.

**First step**: let's fix our daily routine by removing all the bad stuff.
Comment on 'the universal loop' with your proposal fixes for all the things you consider as bad.
We can't have this type of simple barriers every day when we're trying to change the world.

**Second step**: define what your priorities are and order your day by them.
It's extremely important to set your priorities straight because an organized life is a stress-free life.
It will help you spend the day's time where you should really be spending it.

**Third step**: add your uniqueness to your daily routine.
Without your own footprint, your days are the same as anyone else's.
And who wants to be just "another one"?

**Grab everything about yourself that you love and be it more.**

**Get the things you most like doing and do them more often.**

**And more importantly, think about everything about you that might possibly change the world, and add it to your while(true).**

It might not be clear at first sight what I'm talking about, but **you'll soon see it**.

It's something we **all** have, but also something we don't always notice and therefore it goes to waste.
Real change in our daily and future lives **is in our hands**, it has been all this time.

You just have to search for it.
Because it's hidden between the lines of code you wrote today.

\- c0bra$


***
oct0ber 17' - [spotify playlist](https://open.spotify.com/user/c0bra%24/playlist/66z4m7oJJ1R3gq766mdSxP)