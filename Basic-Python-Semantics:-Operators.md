## Arithmetic Operations

Python implements seven basic binary arithmetic operators, two of which can double as unary operators. They are summarized in the following table:

![](https://lh3.googleusercontent.com/d4mUlHEdUa5xH24CDIC0_-1XsB19f1KkYftozYAiKVQOtkAnpH_WUo5FnwzXOU5BNTE_pFicDdVKnseO3e5f68yOF14FiJJVsF1r9krvbiUVDz__67oTVQHdVe5Cf9yCoagKQwc28xZFDjm3ombN0owrPlpxDWDyo7IkTb0Khfao1ylKynS1qqc7lIk_HjBxXI0jJBD_8OPfR7C7J-qHEnmzdjnsDsXMqGNFS8sAlYYqmwAmSo3zPxQmyHjfXxy1jYsCjFf2GHWUkP389_9gXkxbmvLti_lg9kD6TPgkWgvqnaulo2ZeZrJrNbYEaCNJGb6PBW5Mj2C_e3ATeXtr_B6E5qaqvDx3uUtUrJOg5Kt4YcUYmdWwv9jBcvfrzR6WTY9de8PjO3PzcH15LHZnuYLXJRXd_Lj5yOw5RIRDIHMrpmpO-BoF5LnYIU3yg6aRBOTe-vX8rW6qhJut40B1IDlNDkLQ4nHDtqzESfHc7VdDKNLGuQBSOfcBKj9NU_oNxzQR535V4oUuRMRMqFtJzrWkUs1iQhhxGj-gEJd_riWYVwdERUuem9rko2Xqj-3nzfvpK1C2N3AxabCTF0kKI0sQtSinaL0mldg2u9fXGiGovnGJzk0slHqFSLaPRmoNUrtZ8RdhJLxE1jvYpoYKqYn4Uq3YnT9d8CCNPxfXa4465fU9mutXV_vWXV5UL2uq6QJcjIWnyWqT0dwR9Rbxqyw=w539-h334-no?authuser=0)

These operators can be used and combined in intuitive ways, using standard parentheses to group operations. For example:

    # addition, subtraction, multiplication
    (4 + 8) * (6.5 - 3)
    # True division
    print(11 / 2)
    # Floor division
    print(11 // 2)

## Bitwise Operations

Python includes operators to perform bitwise logical operations on integers. These are much less commonly used than the standard arithmetic operations, but it's useful to know that they exist. The six bitwise operators are summarized in the following table:
![](https://lh3.googleusercontent.com/xSol3bLDfJUAC_lECcdqzVkWa5LtvuxAOFBXSter-hP4L1wqaBMM2UIufhdsJB8ukW5SZFb8reYG2RlcipLgpURczm62wlVZJ3bhPg4kE0AtH30oKDzu9pEzY5uvbR8Qcd3t6nutbWrrgu6BgNxi_ZkxZM66A29R2h_eRsI_TsSmpHD7tGz7c2F3xDFuS02qOsRxAiJ0BXJ4fPkUz_Gamc8MJezIvhkEXjVCvhvUsZh9UD6pfrju3pe3QfWrfPk37EFUPWzlIGiZZ9eaCG23D8xJrdJSNShJmHRKTNH9P4PLSkCHkZqZWhz7VILKJTzM3bpJ2yyDwBbi7H5_bh92p6jJ1yVDruPN0OkjyvvQ1xJLpbUdT1Hof1ln0mDcRGJ5o-3QXV4c-bk3KbAW8bE33dvl7qVF_2j7WlZ3yjZM8jTVuXySVpGAHLAEZiLNWNo88QQW7MvicCWuh3eaOzdAUaD8oE3jpWKLbEVUheXKpCLxXUmGFdRm4ZSPxYK_gcYamSO72OwUzdt1trgKqAlS9FBsUIYlEBtKIzqZQtX9liqRdCxpuY9tRTq1Hvn76beWaRuJubSqeKuW1qJs6Ro4Aub4PIIU_6sEjZSiPoAf5p2SLPD_3FVIsQ5mRnDGEbtT1Sak4fis4dAJ2Q-R1fdsYqD4LpozRBXyujkxwZVcaIdPqSaKYmXQEWQXsxgy4DZBlTpRuBZSVtQ9EoRX9-q6ZXc=w480-h239-no?authuser=0)

These bitwise operators only make sense in terms of the binary representation of numbers, which you can see using the built-in bin function:

    bin(10)
    '0b1010'
The result is prefixed with '0b', which indicates a binary representation. The rest of the digits indicate that the number 10 is expressed as the sum 1⋅2^3+0⋅2^2+1⋅2^1+0⋅2^0. 

    bin(4)
    '0b100'
Now, using bitwise OR, we can find the number which combines the bits of 4 and 10:

    4 | 10
    14
    bin(4 | 10)
    '0b1110'
## Assignment Operations

    a = 24
    print(a)
    24
We can use these variables in expressions with any of the operators mentioned earlier. For example, to add 2 to `a` we write:

    a + 2
    26

If we want to update the variable `a` with a new value we could combine the addition and the assignment and write `a = a + 2` Because this type of combined operation and assignment is so common, Python includes built-in update operators for all of the arithmetic operations:

    a += 2  # equivalent to a = a + 2
    print(a)
    26
There is an augmented assignment operator corresponding to each of the binary operators listed earlier;
![](https://lh3.googleusercontent.com/F-gHXjvYLcC-YyAUPTT4OyWWVreoTqsBrESzWvY6E8VIiGFTUYCSAuNkGeQ-HJwVhKjns2OS_C1aKslyw9copcs9TbBKnjgXUpEZd01tzN_yS9TCrbl9d4YZCHkHzVWd2UVowCCIu74pFnWgKbIRA0eFLCZ06WlwuvKXyQ3-DNcA5cEZ7t5Xs6HdvKV6dmNSqLrCwgYmO6cuBg4LMAkXpQFxeMsSxdhXTy_zOXyBZBzxzYK-uViQbnPzsJ6rqcQLlA8YjC1DwQGqbKX276WLoQOuuJZK3IpKNBMx2lOuuUAY9mEKoBO5Xs50df1B5w16a_XBNrwVRQ5YK42wGpkypy5_T60D4djyYH2dMOPiJen9N0Fh5UelWwDY3zkW73pxAqnQH_1yre63kFmfeyQwjcGesPtgS7zTWx5JOZuODDs6MkrRQmsPaXhiv9B6c8Hf0_JspPgOeSzEJBPl3ACfwILi03QusWUv9c3AxxplhXVyAdMnJ3WussWt9J3aINWQC157NZR3Y0F4oDxi_ltz_6WNRQXrYRWJ676RaSST0Nt_1q4rIwWt_lIWHeGlYslpI3zZ-MbvNS8r_1HyMAPyRdSIU-KdGibKnauex5UVbVYksCCSQrSGBTvKFgYhrATtaOUpfTof8Qde-fyogZ4GMM04z2y2vZv9Q9RCGz-m9GBukd8naOAeVyydHB7Qb6R8QmiqUqJx7Mu1Xa2FoaPA4WQ=w345-h122-no?authuser=0)

Each one is equivalent to the corresponding operation followed by assignment: that is, for any operator "`■`", the expression `a ■= b` is equivalent to `a = a ■ b`, with a slight catch. For mutable objects like lists, arrays, or DataFrames, these augmented assignment operations are actually subtly different than their more verbose counterparts: they modify the contents of the original object rather than creating a new object to store the result.

## Comparison Operations
Another type of operation which can be very useful is comparison of different values. For this, Python implements standard comparison operators, which return Boolean values True and False. The comparison operations are listed in the following table:
![](https://lh3.googleusercontent.com/7G34nYstoHRmkLZs0aMLmozOdJbCw0hIhSewNBbtKKuwgxtHoFN230ESb-TOwe-RJ3kdsZ4TLDhnfdcBkM4V4J68dXrCjrProFFmPM5AnFBZVvFBDMxRmcczjD8YwW7lomjAI62wuvkVG7AOt9fZnmwT-gQe0v1251BrInWo59JjTRhm-SLtMfYcn_4EC6vy11Yd6KAo6mzkjTrTZxfJpYNSndbvVcNdNPKH-AByoR_N-cvDFMxh5xzNxoNgFsah0RUH6Igo2VT9EhqJkAkKoeh08jOGKdciQTXIMdSg5iy7VhSJdeTX98x0zRZQx43wofiikf8x567eN_fM0usPe4ud7t2tGFkwshVuNoNdqVoDhZCmzScb7nbWAJJOBn_zrsVTRnwPHPkyQxbwyu2BpLn1lNEpvwHYb3m5F8-twszhJUdO78CKa0-WVrusvSw6gzbq3DolNeSOgx587gSbhVGjjmRVQcA95-lUsZ1kPkk_glMsk1fBprjAazk6997hQw3NWqnVm1gf0v8XmLC042saDhxM9VrEJF_NM1F3xnwqcE8nqU1lCJTw9zygH6h0B8MgFd-AGpQMEwpo1VKSYT8BF_J5vLQ1CzVq1d7dlCgVq-YYn7kwkmxqGrW-ZVl5GunAcUYziQi9TbJXU8PtpRMg3nMObGqZn1HzoAULgna5lQkXAasIJmJAgQMC9Bf9s428sJ13VY4pkT76dfmPD8M=w610-h144-no?authuser=0)

Comparison operators can be combined with arithmetic and bitwise oporatores to express a wide range of tests for numbers. For example, we can check if a number is odd by checking that the modulus with 2 returns 1:

    # 25 is odd
    25 % 2 == 1
    True
    # 66 is odd
    66 % 2 == 1
    False
We can string-together multiple comparisons to check more complicated relationships:
    # check if a is between 15 and 30
    a = 25
    15 < a < 30
    True

Recall that `~` is the bit-flip operator, and evidently when you flip all the bits of zero you end up with -1.
    -1 == ~0
    True
## Boolean Operations
Python provides operators to combine the values using the standard concepts of "and", "or", and "not". Predictably, these operators are expressed using the words `and`, `or`, and `not`:

    x = 4
    (x < 6) and (x > 2)
    True
    (x > 10) or (x % 2 == 0)
    True
    not (x < 6)
    False
Boolean algebra aficionados might notice that the XOR operator is not included; this can of course be constructed in several ways from a compound statement of the other operators. Otherwise, a clever trick you can use for XOR of Boolean values is the following:

    # (x > 1) xor (x < 10)
    (x > 1) != (x < 10)
     False
These sorts of Boolean operations will become extremely useful when we begin discussing control flow statements such as conditionals and loops.

One sometimes confusing thing about the language is when to use Boolean operators (`and, or, not`), and when to use bitwise operations (`&, |, ~`). The answer lies in their names: Boolean operators should be used when you want to compute Boolean values (i.e., truth or falsehood) of entire statements. Bitwise operations should be used when you want to operate on individual bits or components of the objects in question.

## Identity and Membership Operators
Like and, or, and not, Python also contains prose-like operators to check for identity and membership. 
![](https://lh3.googleusercontent.com/dW9ujBOKF1ESoGaENUGH4ZwvvXUKtNgsifKQeXEahBYU5tvIfeSYXxRD02_pFJi9lIT0blbjQHBMKd_8jitgjMiWqm5F41Lxh8VkbfNbGl76XpcHCqfF-s-EP1v87w5ZlkvJkqsqrjd8QeOkJ9f45fk1EmUU__J3E69cA7uID67tWZ0qjGajjsXbwiTxFOdy8tMRSLrqRsdszVNHJNeLFQleH5u2P2-EeLxfCBaKk7jEkBL7h1x7Uckkl02GEY48XSmdmiDFXIARezcI6IfUAakUe4L07WN2yevapVWyR6X0_vEtkaqJEJg2AZ_nR1dhwITXdnw29A0GoaLZhaIhje7uvSuSXaMKPdSy3FT8_0k50kICn9NBOtj3L7QTsDHBOPyCAPcFY78C-YaNiiCf0eEdmJqscvD4iv6SllNG5Dh7o5Kz--7P_TUu8oOHUHskPilW_zZVgyzUlDad3qxqDURIQUYbLjYY14O_AELDmd1dsqUKDdX8_d-6Jpu_YxtV13ZyLqKzwZQdWVDrqcBqcTht8bRiuxHTDqMSAGfVFugEJadfmFFnjWTLxo0Ux0sSesfcXxR0q2x0DYBZODt2zETA-Ji35yhCDeO3npJN_dOAa6McyV_CnbHRBMvUw1WY_Xvd7RMQhg3rqoz8jcpuWUasw_wcE2xm7sYImvhj4nGhmNRynL6R3AmBXwTP0jAuY2VCCF_6r01IaujRMUD1gyU=w453-h195-no?authuser=0)

**The identity operators**, `is` and `is not` check for object identity. Object identity is different than equality,

    a = [1, 2, 3]
    b = [1, 2, 3]
    a == b
    True
    a is b
    False
    a is not b
    True
What do identical objects look like? Here is an example:

    a = [1, 2, 3]
    b = a
    a is b
    True

**Membership operators** check for membership within compound objects. 

    1 in [1, 2, 3]
    True
    2 not in [1, 2, 3]
    False