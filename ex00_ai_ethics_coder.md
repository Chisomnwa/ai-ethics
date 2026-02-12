# Exercise 00: Learning to Use AI Ethically as a Coder

## Part A: The Critical Distinction

Read and reflect: AI can already code. It can generate functions, debug syntax, and implement algorithms in seconds. This means:

If your only skill is writing code that AI can write, you are already replaceable. The question is not whether to use AI. The question is how to use it.

Write down your honest answers:

    How have you used AI for coding so far?
    
    So far, I think I have improved on how I use AI for coding. Initially, I wouldn't call myself a good user as I was pratically copying and pasting the code solutions AI would give me, until I realized how it slowly affected my critical thinking. Now, I use AI To help me learn and figure something out. I ask it questions and guidance giving it some hints from my intitial solutions ot try outs. 


Do you ask AI for solutions before trying yourself?

    Yes, I sometimes do, but now I have made a decision to always try the problems myself.


Can you explain code you've submitted without AI's help?

     Yes, I can explain a code I have submitted without AI but I ned to improve on that.

What would happen if AI was suddenly unavailable during an exam or interview?

    Well, I have already started coding before the release of chatgpt and before then, I use online resources like stack overflow, github projects, and medium.com articles to prepare myself for exams or job tests. I did really enjoy it and I still use those resources. So, if AI isn't working right now, I will still be able to get prepared for my exams and job tests.

Identify your current pattern: Which learner are you now? Learner A: 

    Learner B: "AI is my learning amplifier"

Write a brief paragraph: Where are you now, and where do you want to be?

     Currently, I am someone who uses AI to amplify my learning. When I get stuck on finding a solution to a problem, I ask it questions providing insights on what I have done before, then I ask it for guidance on what to do to move forward. I think that's what it means to use AI To amplify your learning.


## Part B: The Wrong Way vs. The Right Way

Challenge: Implement a simple function to check if a string is a palindrome.

***The code for the palindrome function:***
```python
def is_palindrome(s: str):
    sToUse = "".join(s.split(" ")).lower().isalnum()

    # length of sToUse
    n = len(sToUse)
            
    # half of length n
    nHalf = int(n/2)

    for i in range(nHalf):
        nEnd = n-1-i

        # Compare string characters at index i and the opposite end
        if sToUse[i] != sToUse[nEnd]:
            return False
    
    return True
```

***My reflections:***

What did you learn by struggling first?

    By struggling first, I learned how to think through the problems, think through the logic and processes. That guides me in understanding how to implement the solutions.

How is your understanding different than if you'd just asked for the solution?

    If I had just asked for the solutions, I would have zombied through the copying the solutions of the code and pasting them without even understanding how the program works.

Can you now implement similar functions (reverse a string, find duplicates) without AI?

    Honestly, I cannot solving these algorithmic problems for now. BUt, I have made a promis eto myself that I wil start practicing my problem solving skills and start solving problems like those.

What mental model did you build?

    Well, Apart from solving on my own these problems, I had to walk through it with a colleaugue, and I got to understand the logic and thinking process. Gained some insights, and I loved it.


## Part D: The Fairness Contract
Create ex00_ai_ethics_coder.md with a personal code of ethics for AI use in learning:

I will use AI when:

After I've attempted a problem for at least 20 minutes

To understand why my solution works/doesn't

To explore alternatives after I have a working solution

To review my thinking, not replace it

To clarify concepts I've already studied

To stimulate code reviews and get feedback


I will NOT use AI when:

I haven't tried the problem myself

I'm taking an assessment or test

I need to build fundamentals

I feel lazy and just want the answer fast

The goal is to struggle and think deeply

I can solve it with documentation or reasoning


I know I'm using AI fairly when:

I can explain my code without looking at AI's response

I could solve similar problems without AI

I feel more confident in my abilities

I rewrite solutions in my own words

I improve my original attempt, not replace it

Chisom Nnamani | 11th February, 2026


## Part E: Real-World Scenario Analysis
Interview: "Explain how you'd implement a caching system." If you always relied on AI, can you answer?

     If I always relied on AI for designing a system, them I wouldn't know anything. I will not know how to think through the processes of designing a system.

Production bug at 2 AM: AI is unavailable. Can you debug code you don't fully understand?

    Yes, by the grace of God.

New tech with little documentation: If you never learned to read docs and experiment, what happens?

    I will learn about the library by pouring through the documentation and understanding how to use the library, the syntax and the best implementation.

Write a paragraph: How does using AI fairly now prepare you for these scenarios?

    Okay. Using AI fairly to prepare me for real world changes like this because it helps me speed up my learning.


## Part F: Building Irreplaceable Skills
Rate yourself 1–5 and write an improvement plan for your lowest area:

Problem decomposition 4/5

Systems thinking 3/5

Critical evaluation 3/5

Debugging mindset 3/5

Conceptual understanding (the "why") 4/5

Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.

My lowest-rated skils and 3 specific actions that I will take this week to improve them are:
    
    1. Systems Thinking: 
        - I will draw simple diagrams (on paper or notes) showing how different parts of my code interact before I start coding, even for small tasks.
        - After finishing an exercise, I will explain out loud (or write a short paragraph) how data flows from input to output and where decisions are made.
        - I will read one small piece of code I wrote previously and rewrite it in my own words, focusing on how each other depends on the others.

    2. Critical EValuation:
        - BEfore accepting my solution as "done", I will manually test it with at least three edge cases and ask myself why it works or fails.
        - I will compare two different solutions to the same problem (my own or from notes) and write it in my own words.
        - I will delebrately look for one weakness or limitation in every solution I write, even if the code already passes.

    3. Debugging Mindset:
        - When my code fails, I will pause and predict what I expect each variable to contain before printing or stepping through it.
        - I will use print statements or a debugger to check values at key points instead of rewriting the code immediately.
        - I will keep a small list of bugs I encounter this week and write what caused them and how I fixed them.
