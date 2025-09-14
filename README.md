## Task Objective:

Open source AI models like CodeLlama are great helpers for learning Python, and they can do more than just fix code—they can gently guide a student to deeper understanding in a way that feels natural and human.

How CodeLlama Helps With Python Learning
If a student writes code, the model can read it and give simple feedback. For example, if a student forgets a case in a function, CodeLlama can point it out: “Looks like when n is 1, your function returns 0. Shouldn’t it return 1?” This isn’t just about error fixing—it’s about nudging the learner to think for themselves.

The model can also ask questions like: “What would happen if the input is negative?” or “Why do you use a for loop instead of while?” These questions help a student see what they do and don’t understand, without giving away the answer.

If there’s a common mistake (like writing lambda functions inside a loop and getting weird results), CodeLlama will explain, in simple terms, why it happens and what to try instead: “The lambda uses the final value from the loop. Try adding k as a default argument in the lambda—this will fix it.” This makes the learning stick.

It can even write basic tests, so students can check their work. “Write two test cases and see if your function passes them.” This makes students think about edge cases and encourages self-checking.

How It All Feels Human
Instead of just spitting out answers, the model asks gentle questions and explains things simply—just like a helpful teacher or a coding buddy. It never just says “here’s the solution.” Instead, it encourages curiosity and next steps (“What might happen if you try…?”). This way, learning becomes relaxed, thoughtful, and interactive, not robotic or overwhelming.

So, CodeLlama is a good fit—it’s like having a friendly mentor who reviews code, points out where things might not work, asks what the student is thinking, and helps them dig deeper, all while letting them find their own way.


## Research Plan Outlining

First, I’d start by searching for AI models that are open source and designed for code analysis and educational purposes, especially those that work well with Python code. I’d read their documentation and community feedback to see how people use them in classrooms or learning tools. Then, I’d look deeper: checking if the models can give meaningful feedback, ask smart questions that push students to think, and help spot where a student’s understanding is weak—but without spilling the answer. During this step, I’d focus on models like CodeLlama and see how well their comments, questions, and code suggestions fit the real goals of teaching Python.

Next, I’d set up tests with real student Python code and typical classroom examples. I’d watch for whether the models could explain mistakes clearly, encourage students to try new fixes, and offer prompts that guide—not just hint at—better solutions. I’d collect feedback from a few actual learners and teachers, asking them if the AI’s advice felt useful, respectful, and helped them learn. The big goal is making sure the model truly supports both teachers and students—so my decision would rely on what really happens in those tests, and how well the model adapts to different learning styles and levels. If it passes those checks, it’s a keeper; if not, I’d explain clearly what’s missing and keep searching for something better.


## Reasoning Answers

1. A model is suitable for high-level competence analysis when it doesn’t just recognize correct answers or code—it understands the deeper logic, reasoning, and creativity behind a student’s solution. The best models notice why and how someone does something, spot clever shortcuts or flawed logic, and can explain their findings in clear language. It’s like a teacher who sees not just what was done, but why, and helps the student strengthen their thinking as they learn.

2. To check if a model generates meaningful prompts, I’d ask real students to use it on actual assignments and see if its questions helped them think differently or spot their own mistakes. For example, do the prompts make students pause and reconsider a concept, revisit their logic, or try out a new approach? I’d listen to their feedback, look for improvement in their answers or code, and watch for genuine “ah-ha” moments where deeper learning happens.

3. Often, the trade-offs are about balance. Accurate models might be complicated or expensive, while simpler ones are easier to understand but can miss tricky details. Highly accurate and complex models might produce hard-to-understand feedback, making students confused or discouraged. On the other hand, models that are simple and cheap might give clear advice, but it could be too basic or miss deeper learning gaps. The challenge is finding the sweet spot where a model is smart, fair, and affordable, while also being easy for people to learn from.

4. I chose CodeLlama because it’s designed for Python, open source, and known for offering helpful feedback and thoughtful prompts—not just code fixes. Its strengths are in understanding student thought processes, asking helpful questions, and letting learners build their own knowledge. But it’s not perfect: its explanations can be robotic at times, and it may struggle with truly creative or unusual solutions. It’s a great starting point, but it works best when paired with human support and ongoing refinement.


## Set up Instructions


-> First, copy the repository’s URL link from GitHub.

-> Open your computer’s terminal (Command Prompt, PowerShell, or Bash).

-> Type this command and paste the URL after git clone:


git clone https://github.com/Mansi2821/FOSSEE-task-3.git
Press Enter. This downloads the files to your folder.

-> Next, go to the new directory:

cd FOSSEE-task-3

-> Inside, you’ll see the README file. To open it, you can use a text editor like Notepad, VS Code, Sublime, or Nano. For example, with VS Code, type:

code README.md

That’s it! Now you have the files on your computer and can read or edit the README file.