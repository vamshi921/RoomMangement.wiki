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
| DOB           | BIGINT        | 20   |       |

## address
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| ATID          | Varchar       | 45   |    Primary Key   |
| ADDRESSREF    | Varchar       | 45   |    UNIQUE,FOREGIN KEY(UTID OR ROOMID)|
| HNO           | Varchar       | 55   |    NOT NULL      |
| ADDRESS1      | Varchar       | 100  |    NOT NULL       |
| ADDERSS2      | Varchar       | 100  |                  |
| CITY          | Varchar       | 45   |    NOT NULL      |
| STATE         | Varchar       | 45   |    NOT NULL       |
| PINCODE       | INT           | 06   |    NOT NULL       |

## rooms
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| ROOMID        | Varchar       | 45   |    Primary Key   |
| ROOMNAME      | Varchar       | 45   |    UNIQUE|
| ROOMDESCRIPTION | Varchar       | 55   |    NOT NULL      |
| CREATEDBY     | Varchar       | 45  |    NOT NULL,FOREGINKEY(UTID) |
## userrooms
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| URTID        | Varchar       | 45   |    Primary Key   |
| UTID         | Varchar       | 45   |    FOREGINKEY(UTID)|    UNIQUE(UTID,ROOMID)
| ROOMID       | Varchar       | 45   |    FOREGINKEY(ROOMID)|
| ROLE | Varchar       | 25  |    NOT NULL      |

## expensecategories
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| ECTID        | Varchar       | 45   |    Primary Key   |
| CATEGORYNAME        | Varchar       | 45   |    UNIQUE, NOT NULL|   
| DESCRIPTION       | Varchar       | 45   |    |
| ACCESSREFERENCE | Varchar       | 45  |    NOT NULL(GLOBAL/USERID/ROOMID)      |
## expensetags
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| ETID        | Varchar       | 45   |    Primary Key   |
| TAGNAME        | Varchar       | 45   |    UNIQUE, NOT NULL|   
| DESCRIPTION       | Varchar       | 45   |   |
| ECTID | Varchar       | 45 |   FOREGINKEY(ECTID)    |

## expenses
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| EXPENSETID        | Varchar       | 45   |    Primary Key   |
| TAGNAME        | Varchar       | 45   |    UNIQUE, NOT NULL|   
| TIMESTAMP       | BIGINT(20)       | 45   | NOT NULL  |
| PLACE | Varchar       | 45 |   NOT NULL    |
| PAIDBY | Varchar       | 45 |   NOT NULL    |
| ECTID | Varchar       | 45 |  NOT NULL, FOREGINKEY(ECTID)    |
| ETID | Varchar       | 45 |   NOT NULL, FOREGINKEY(ECTID)   |


## expensereports
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| REPORTID        | Varchar       | 45   |    Primary Key   |
| FROMTIME        | BIGINT        | 45   |    UNIQUE, NOT NULL|   
| TOTIME          | BIGINT(20)    | 45   | NOT NULL  |
| TOTALEXPENSE   | BIGINT(20)      | 45 |   NOT NULL    |


## expensereportdetails
| Column        | Datatype      | size |   Constraints    |
| ------------- |:-------------:| ----:|:----------------:|
| REPORTID        | Varchar       | 45   |    Primary Key   |
| UTID            | BIGINT        | 45   |     NOT NULL|   
| TOTALSPENT    | BIGINT(20)    | 20   | NOT NULL  |
| SHARE         | BIGINT(20)      | 20 |   NOT NULL    |
| ADJUSTMENTAMOUNT   | BIGINT(20)      | 20 |   NOT NULL    |
| ADJUSTMENTPERSONS   | VARCHAR      | 245 | UTID(, separated)     |

