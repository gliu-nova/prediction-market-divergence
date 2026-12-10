"I want to build a new project named "bobagraph". "bobagraph" is a graph-based social networking app' targeting a close-knit, invite-only community of Chinese or East Asian diaspora in the West. 


Core Features (MVP):
User authentication (email/password + OAuth with Google)
User profiles (name, photo, bio, location, school/company)
Friend/connection system (users can send and accept connection requests)
Visual graph display: When a user views their network, they see an interactive graph where nodes are users and edges are connections
Users can choose how much of their graph can be seen by other users of bobagraph vs their friends/close connections on bobagraph. The public, everyone not on bobagraph can not see anyones graphs. Users can filter graph based on work/professional connections, romantic connections, friend
connections, family, tennis hitting partners, pickleball hitting partners, etc. Users can also filter which type of connections is visible to which people. 

The users shouldn't have to deal directly with neo4j. They should have an easy intuitive interface that allows them to build their graph without cypher query knowledge. 
Mutual connection discovery: Users can see how they're connected to others (e.g., 'You and Alex are connected through Sarah'). 
Basic messaging between connected users
Tech Stack:
Database: Neo4j AuraDB (free tier) for the graph data
Backend: Node.js with Express (or suggest a better option)
Frontend Web: Next.js with React
Mobile: React Native (prioritize iOS, but should work on Android)
Authentication: Use a service like Clerk or Auth0, or build custom JWT auth
Styling: Tailwind CSS for a clean, modern look
UI/UX:
Mobile-first design with a bottom navigation bar (Home, Graph, Messages, Profile)
The main 'Graph' tab shows an interactive visualization of the user's network using a library like Cytoscape.js or React Flow
Dark mode by default with a purple/pink accent color palette (inspired by taro/boba aesthetics)
Clean, minimalist design similar to Instagram but focused on the graph visualization, not a photo feed
Deployment:
Use the same github actions cloudflare infrastructure I use for the rest of my projects in /projects/, for example acupuncture-business, twitter-bot, and/or wacta-scoring. 
Neo4j: Use Neo4j AuraDB cloud (free tier)


Onboarding:
Invite-only: New users need an invite code from an existing user to sign up
On first login, users are prompted to connect their contacts or manually add friends to build their initial graph
Please generate the complete project structure, including:
Database schema for Neo4j (nodes: User, edges: CONNECTED_TO with properties like 'since' date)
Backend API endpoints (auth, users, connections, graph queries)
Frontend React components for the web app
React Native components for the mobile app
Setup instructions for Neo4j AuraDB, backend, and deployment