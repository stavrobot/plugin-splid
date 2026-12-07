# plugin-splid

A Stavrobot plugin for managing shared expenses via [Splid](https://splid.app).

## What it does

This plugin lets you interact with your Splid expense-sharing groups through Stavrobot. You can:

- Check who owes whom and how much (**get_balance**)
- List recent expenses and payments (**get_expenses**)
- List the members of the group (**get_members**)
- Add new expenses to the group (**add_expense**)
- Record payments between members (**add_payment**)

## Installation

Tell Stavrobot:

> Install the plugin at `https://github.com/stavrobot/plugin-splid`

Then configure the invite code for your Splid group:

> Configure the splid plugin with the invite code `ABC DEF GHI`

You can find your group's invite code in the Splid app under group settings.

## Approvals

On a Stavrobot version that supports tool approvals, `add_expense` and `add_payment` need your approval for every call, because either changes what the members of your group owe each other. When the agent calls either, nothing is added until you approve, and Stavrobot sends you an approval request. You can approve that one call, or allow the tool as a whole for 1 hour, for 1 day, or always. You can see and revoke approvals on the `/approvals` page of the web interface.

`add_expense` and `add_payment` have separate approvals: allowing one does not allow the other. `get_balance`, `get_expenses` and `get_members` only read and need no approval.

Older Stavrobot versions ignore this setting and add expenses and payments without asking.
