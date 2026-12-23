# The K12 Stack API

An API lets one program read from another. This page is for a district's IT team and the vendors it works with.

**It's off to start.** A System Architect turns it on, one stack at a time.

## Two kinds of key

- **A district key** belongs to one named program. It can read a stack only after the head of that office agrees.
- **A person's key** belongs to someone an architect has added. It sees what that person can see, and it stops when their access ends.

A key is shown once, so copy it then. Every key ends within a year.

## What it can do

- **Read lists,** such as work orders, building equipment, change orders or utility bills.
- **Send rows in,** for the lists that allow it. They go through the same checks as a file.

There is a limit on how many calls a key can make, and every call that gets in is logged, without the rows it carried.

## What stays out

- **Never available:** student records, grades, pay rates, appraisals, signatures and sealed records. The one thing about students is a count by campus and grade. The API can't approve anything or make a payment.
- **Left out unless an architect allows it:** people's names, their contact details, hours, substitute pay, and most notes and descriptions. An architect can allow one column to one named program, with a reason and an end date. The other architects and the head of that office are told.

## Where to look

As a System Architect, open **Core** and press **API** on the Overview. On the iPhone it's in **Settings**. In the demo you can try the settings, but the keys there don't answer. The commands and current limits are in the [API design notes](https://github.com/k12stack/k12-stack/blob/main/docs/design/api.md).

The API is new, and we've only tried it with made-up data.
