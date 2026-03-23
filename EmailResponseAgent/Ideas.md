I want to build an email reply agent for gmail.
use gmail API to fetch everything for primary inbox.
The agent should craft the reply using Gemini API
There should be supabase database where the knowledge is stored
Basically we hav courses or programs regarding which we will receive emails
So when the reply is crafted it should refer to document mentioning the program info
I need the ability to modify the email frafted by AI before sending (if required)
In the supabase the original email drafted by AI and hte one I sent should be stored
The frontend should be deployed on vercel. If backed functions are need use railway
You should never send an email automatically
The user should approave with one button click
Implement authentication so that only the owner of hte email has access
The login can be via google login

for every email reply, there should be a Star rating and textual feedback option and that should be stored on supabase

The existing knowledge base in the csv file in the working directory should be converted to a vector database and stored in Supabase. You will have to perform RAG to perform relevant information from the vector database

The implementation should happen in phases. So you should plan first, ask my preferences and then execute in phases