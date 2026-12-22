# Rapondi Labs plugin for Claude

Lets Claude pay bills, set money aside and watch an account for you, inside
rules you set. Rapondi Labs is a demo: all the money is simulated.

## Install

In Claude Code:

    /plugin marketplace add MrPenn/rapondi-plugin
    /plugin install rapondi@rapondi-labs

Then run `/mcp`, choose rapondi and sign in. The Rapondi page asks for your
passkey, and you need a Rapondi Labs demo account with a grant for Claude.

Then ask Claude: "What bills are coming up?"

## What is in it

- `.mcp.json`: the address of the Rapondi Labs demo server.
- `skills/rapondi/`: tells Claude which tool to use, what each answer means,
  and what never to do.

Rapondi's rules decide every request that moves money. Claude only asks.
Never paste account or routing numbers into a chat.
