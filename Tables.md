# Tables
1. [users](#users)
2. [address](#address)
3. [rooms](#rooms)
4. [userrooms](#userrooms)
5. [expensecategories](#expensecategories)
6. [expensetags](#expensetags)
7. [expenses](#expenses)
7. [expensereports](#expensereports)
8. [expensereportdetails](#expensereportdetails)



## users

| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| UTID          | Varcahr       | 45   |    Primary Key   |
| USER ID       | Varcahr       | 45   |    UNIQUE, NN    |
| NAME          | Varcahr       | 85   |    NOT NULL      |
| EMAIL         | Varcahr       | 55   |    UNIQUE, NN    |
| PHNO          | BIGINT        | 10   |    UNIQUE, NN   |
| PASSWORD      | Varcahr       | 32   |    NOT NULL      |
| DOB           | BIGINT        | 20   |    Primary Key   |

## address
## rooms
## userrooms
## expensecategories
## expensetags
## expenses
## expensereports
## expensereportdetails

