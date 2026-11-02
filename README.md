Practical 3: Palindrome, Branches, and Merge Conflicts
This practical uses two branches: GIT-EXAM-1 and GIT-EXAM-2.

Step 1: Initialize the repository
mkdir PalindromeProject
cd PalindromeProject
git init
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/PalindromeProject.git
Create the GitHub repository before adding its remote URL.

Step 2: Create program1.py
notepad program1.py
Write:

for i in range(1, 11):    print(i, "square =", i * i)
Step 3: Create the first branch
git switch -c GIT-EXAM-1
Create program2.py:

notepad program2.py
Write:

s = input("Enter a string: ")if s == s[::-1]:    print("Palindrome")else:    print("Not a palindrome")
Expected output:

Enter a string: madam
Palindrome
Step 4: Commit and push the first branch
git add program1.py program2.py
git commit -m "Add squares and palindrome programs"
git push -u origin GIT-EXAM-1
To also publish the main branch:

git switch -c main
git push -u origin main
This last command is appropriate if main does not already exist. If it already exists, use git switch main and push it instead.

Step 5: Create the second branch
Switch back to the first branch and create the second:

git switch GIT-EXAM-1
git switch -c GIT-EXAM-2
The second branch starts with the files and commits from GIT-EXAM-1.

Step 6: Modify program1.py to demonstrate a conflict
On GIT-EXAM-2, replace the contents of program1.py with:

for i in range(1, 6):    print(i, "cube =", i ** 3)
Commit and push:

git add program1.py
git commit -m "Modify program1 to print cubes"
git push -u origin GIT-EXAM-2
Now switch to GIT-EXAM-1 and make a different change to the same lines in program1.py:

for i in range(1, 11):    print(i, "double =", i * 2)
Commit and push that change:

git add program1.py
git commit -m "Modify program1 to print doubles"
git push
Step 7: Merge the first branch into the second branch
Switch to GIT-EXAM-2:

git switch GIT-EXAM-2
Merge the latest changes from GIT-EXAM-1:

git merge GIT-EXAM-1
Because both branches modified the same lines differently, Git will likely report a merge conflict.

Note: A conflict is expected here because you deliberately changed the same lines on both branches.

Step 8: Resolve the conflict
Open the conflicting file:

notepad program1.py
You may see something like:

<<<<<<< HEAD
for i in range(1, 6):
    print(i, "cube =", i ** 3)
=======
for i in range(1, 11):
    print(i, "double =", i * 2)
>>>>>>> GIT-EXAM-1
Replace the entire file with the version you want to keep. For example:

for i in range(1, 11):    print(i, "square =", i * i)
Save the file, then run:

git add program1.py
git commit -m "Resolve merge conflict"
git push
The conflict is resolved once you remove the conflict markers and commit the resolution.

Step 9: Demonstrate differences
git diff main..GIT-EXAM-1
git diff GIT-EXAM-1..GIT-EXAM-2
git branch -a
To create a pull request from GIT-EXAM-2 to GIT-EXAM-1:

Open GitHub.
Click Pull requests → New pull request.
Set base to GIT-EXAM-1.
Set compare to GIT-EXAM-2.
Create the pull request.
Merge it after checking the changes
