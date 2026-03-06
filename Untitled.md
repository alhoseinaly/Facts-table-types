#                                                     Facts Tables Types

The first time I heard about “types of fact tables,” I was a bit surprised.
Fact tables have different types? Why? How do they differ? And when should each one be used?

Curious about this, I decided to take a deeper dive into the topic and better understand how fact tables are structured in data warehousing.

So, what types of fact tables exist?

### There are four main types of fact tables:

1.Transactional Fact Tables

2.Periodic Snapshot Fact Tables

3.Accumulating Snapshot Fact Tables

4.Factless Fact Tables

Each type serves a different analytical purpose and is designed to capture data in a specific way depending on the business process being modeled.

### Let’s start with the first type: Transactional Fact Tables.

A transactional fact table simply means:
1 row → 1 transaction.

![image.png](attachment:image.png)

It’s the most common and widely used type of fact table. In the example in the picture, we can clearly see that each row represents a single transaction, but it can still contain multiple measures like amount and quantity, along with the foreign keys that link the row to the different dimensions.

This type gives a lot of flexibility when it comes to analysis because it focuses on every single transaction.

For example, we could group by Customer ID to understand customer behavior and buying patterns. Or we could focus on Product ID to see which products are being consumed during a certain period of time, which can help businesses restock early and keep customers satisfied.

But all this analytical flexibility comes with a cost.

Since the table stores every transaction, it grows very quickly and can become extremely large over time, which may lead to performance challenges if it’s not handled properly.

### What if the project you’re working on requires identifying sales trends over time?
### Or what if the luxury of having 1 row per transaction simply isn’t available in your work environment?

## This is where Periodic Snapshot Fact Tables come to the rescue.

The second type of fact table, Periodic Snapshot, basically means:
1 row → aggregated measures from many events (transactions).

![image.png](attachment:image.png)

In the example in the second picture, we can see that the table contains multiple measures, but usually fewer dimensions compared to transactional fact tables.

With this type, the main goal is to discover trends. For example, comparing metrics across different months to identify growth patterns, or monitoring sales performance over specific time periods.

Another advantage is that these tables are usually not enormous in size. They don’t grow as rapidly as transactional tables, but they still grow steadily over time.

Because of that, they often offer a nice balance between performance and analytical insight.

## The third type of fact table is Accumulating Snapshot Fact Tables.

Accumulating Snapshot Fact Tables means simply 1 Row -> summarization of many events between a specified beginning and ending.

![image-2.png](attachment:image-2.png)

We can clearly see that there are many dates in the fact table such as order date, received date, stocked date, and sold date. These dates represent the different stages in the lifecycle of the process, basically the beginning and the ending of that lifespan.

This table could also contain measures like number of products or damaged products, which would allow us to gain valuable insights about what happened during the lifecycle the table represents.

If the table contained these kinds of measures, we could say that Accumulating Snapshot Fact Tables contain some measures but a lot of date dimensions, since each date usually represents a stage in the process.

Honestly, these types of tables aren’t very common and you might rarely encounter them. But if you're interested in tracking inventory, monitoring order fulfillment (tracking the time it takes for orders to move through each stage), or optimizing inventory management, then this type of fact table could be very useful.

## the last type of fact tables, Factless Fact Tables.


![image.png](attachment:image.png)

It simply serves as a bridge between dimensions. It has no measures or numerical facts in it. Its only role is to bring dimensions together, and sometimes simple filters can be applied to gain insights (mostly counts).

The kind of insights we can get from this table are mainly count-based, like figuring out how many customers we had in the past two months.

## And that’s pretty much it. Four types of fact tables, each designed for a different kind of analysis. Once you start noticing them, you’ll realize how much the structure of the fact table can shape the kind of insights you’re able to get from your data.

## Resources : 
https://www.udemy.com/course/data-warehouse-the-ultimate-guide/learn/lecture/31868650#overview

https://medium.com/@changuru2023/types-of-fact-tables-data-warehouse-cec3cfaa2efe


```python

```
