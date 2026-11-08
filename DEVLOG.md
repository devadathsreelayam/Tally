## Progress

- **07-11-2026** - Setup virtual environment, updated license, completed assignemnt 0


## Assignemnt 0

**MIT Licnese**

- What is allowed: Commercialisation, modification, distribution, sublicensing, private use, selling
- What is not allowed: Removing notices, holding authors liable, using names for endorsement, delete the original licensse file.

**1. What does git add actually do? What is the staging area for?**
The command `git add` adds a particular file to the staging area of git's tracking. The staging area is an intermediate step before committing the version into the local repository. The staging area lets developers build deliberate commits. If five files were changed for two unrelated reasons, you can stage and commit them as two clean commits.

A file once stages but edited will appear as staged and unstaged because, it tracks changes and not files. The first one takes a snapshot of the file when you added to the staging area (staged). The second one takes the snapshot of the newly edited file. So both exist simultaneously as one single file.


**2. What’s the difference between merge and rebase, and when would a team ban one of them?**
- **Merge** creates a new commit with two parents, unless it can fast-forward. Look up what a fast-forward is.
- **Rebase** doesn’t “alter history from the point the branch started.” It replays your commits on top of a new base, creating brand-new commits with new hashes. The originals are abandoned.

A fast-forward merge in Git occurs when you merge one branch into another, and the target branch has not received any new commits since the source branch was created.


**3. Why should a virtual environment never be committed?**
A virtual environment holds the library files and compiled python files which includes thousands of text files. They contribute heavily to the repository size and make it complex. On top, the environment files are not portable because they contain absolute path to the local directory in which they were created on. A simple requirement file can download and build same dependencies using a pip install command.


Came across a git branch conflict where an accidental commit saved files in the new brnach. Files were safe. Deleted the accidentaly created main branch. The new branch was pushed to remote, a pull request was created, remote was merged and finally local was updated.

---


## Assignment 1

### Problem Statement

People who reside together, work together or travel together face a common problem when it comes to managing the expenses among the group. For convinience, it's common among such friendly groups for one person to pay a bill and others to later repay their share to the first person. But when such expenses become very frequent and when more than a handful of people contribute to the total spendings, it becomes a challenge to keep track who paid what amount and when. Today, when different modes of payment adds up to this complexity.

### Solution

A single application where multiple users can come together and build payment split groups. The spender can create a split request and assign to people in the group. They will get the notification for the payment. The app will keep history of the all payments and their status.

### User Stories

As a ___, I want ___ so that ___

1. As a user, I want to create multiple payment split groups so that each group will have common people whom I share the expenses with.

2. As a user, I want to add people into the split groups using links and QR codes so that even people already without the app can join the group.

3. As a paymant initiator, I want to add a caption, location/shop name and date as additional notes when creating a split.

4. As a payment initiator, I should be able to select all or some of the people in the split group.

5. As a payment initiator, I need to divide the sum among people as equal portions, percentage, or custom amounts.

6. As a payment initiator, I want others to be able to repay using any UPI apps.

7. As a user, I want to see how much money I owe to everyone in a split group and how much money others owe me.

8. As a user, I want to see why this payment was initiated and who initated.

9. As a user, I want one-payment settlement with one person.


### Domain Models

1. User: unique id, name, contact
2. Group: id, group name, mumber (User), created by, created at
3. Expense: id, created by (User), created at, payers (User), total amount, amount per payer
4. Settelement: id, timestamp, payer, payee, amount, note


### Business Rules

- Money splitting - equal, exact amount, percentage splits.

- Leftover paisa - in situations like when 100 rupees is split among three persons, the amount is divided into the maximum allowed decimal values in a transaction. The sum of dividants will never be greater than the split amount.

- Balance computatiom - the settelement balance is calculated among two persons within a split group. All the money person 1 owes to person 2 is summed and is subtracted from the vice versa amount to see how much person 2 owes to person 1. If the balance is negative, it means person 1 owes that much money to person 2.

- Minimum number of payments for settelement:

    Settelement: Person 1 to person 2

    **Pseudo code:**
    
    ```
    p1_to_p2 = 0
    p2_to_p1 = 0

    for split in splits do
        if split.payer = p1 and split.payee = p2:
            p1_to_p2 += split.amount
        else if split.payer = p2 and split.payee = p1:
            p2_to_p1 += split.amount

    settle_p1_to_o2 = p1_to_p2 - p2_to_p1

    if settle_p1_to_p2 < 0:
        // person 2 owes person 1 money
    else:
        // settelement amount = settle_p1_to_o2
    ```

### CLI Specification

Not specifying at this stage. More design decisions needed to be taken.

### Error Cases

1. Negative amounts: split cannot be created
2. Percentages that don't add up to 100: split cannot be created
3. Total amount does not add up to expense: split cannot be created
4. Unknown group members: invite links automatically expire after use or time window. Group admin can remove a person. Primary responsibility of the group members to identify if other members are original.

### Storage choice for v0.1

Not finalised yet. But for the prototype, a sqlite databse will be selected. It is easy to work with and stores locally. But the real data is not in table format. So a NoSQL databse might be needed.

### Open Questions

1. Maximum limit for members in a group.
2. Limit for maximum amount.
3. Group member verification
