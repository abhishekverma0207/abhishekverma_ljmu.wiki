Welcome to the abhishekverma_ljmu wiki!
Mixed integer programming (MIP) is a way of solving problems that involve making decisions using numbers.

- MIP problems have an objective function, which is a mathematical expression that we want to minimize or maximize. For example, we might want to minimize the cost of buying some items, or maximize the profit of selling some products.
- MIP problems also have constraints, which are rules or limits that we have to follow. For example, we might have a budget that we cannot exceed, or a demand that we have to meet.
- MIP problems can have different types of variables, which are the unknown numbers that we want to find. Some variables can be any real number, such as 3.14 or -2.5. These are called continuous variables. Other variables can only be whole numbers, such as 0, 1, 2, etc. These are called integer variables. Some integer variables can only be 0 or 1. These are called binary variables, and they can represent yes/no decisions, such as whether to buy an item or not.
- MIP problems are harder to solve than linear programming (LP) problems, which only have continuous variables. This is because there are many more possible values for integer variables than for continuous variables. For example, if a variable can be any number between 0 and 10, there are infinitely many continuous values, but only 11 integer values.
- MIP problems are solved using algorithms that combine LP methods and branching methods. LP methods are used to solve a relaxed version of the problem, where the integer variables are allowed to be fractional. Branching methods are used to split the problem into smaller subproblems, where some integer variables are fixed to certain values. The algorithm repeats this process until it finds the best solution among all the subproblems.

Branching methods are a way of exploring different choices for the integer variables. For example, suppose we have a variable x that can be any whole number between 0 and 10, but its value in the relaxed problem is 5.7. We can then create two subproblems: one where x is at most 5, and one where x is at least 6. This way, we eliminate the fractional value of x and get closer to an integer solution.

The following flow chart shows an example of how a branching method works:

<img src="https://github.com/abhishekverma0207/abhishekverma_ljmu/assets/41694032/951d507b-bc7b-46e1-90bc-0ccec1e160ca" width="300" height="660">

An example of a MIP problem is the following:

- Suppose you want to buy some books from an online store. There are five books available: A, B, C, D, and E. Each book has a price and a weight, as shown in the table below.

| Book | Price | Weight |
|------|-------|--------|
| A    | $10   | 1 kg   |
| B    | $15   | 2 kg   |
| C    | $20   | 3 kg   |
| D    | $25   | 4 kg   |
| E    | $30   | 5 kg   |

- You have a budget of $50 and a limit of 10 kg for the total weight of the books you buy.
- You want to maximize the total value of the books you buy, which is the sum of their prices.
- You also have some preferences: you prefer book A over book B, book B over book C, book C over book D, and book D over book E.

To formulate this problem as a MIP problem, you can use binary variables xA , xB , xC , xD , and xE to indicate whether you buy each book or not. For example, xA = 1 means you buy book A, and xA = 0 means you do not buy book A.

The objective function is:

maximize 10xA + 15xB + 20xC + 25xD + 30xE

The constraints are:

10xA + 15xB + 20xC + 25xD + 30xE ≤ 50 (budget constraint)

xA + 2xB + 3xC + 4xD + 5xE ≤ 10 (weight constraint)

xA ≥ xB ≥ xC ≥ xD ≥ xE (preference constraint)

xA , xB , xC , xD , xE ∈ {0,1} (integer constraint)
