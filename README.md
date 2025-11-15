🌐 React Context API — Full Explanation

React Context API is a method to share data across multiple components without passing props manually at every level.
It helps solve prop drilling, where data has to be passed through many nested components that don't even use it.

✅ Why do we need Context API? (The Prop Drilling Problem)

Example without Context:

App → Parent → Child → GrandChild


If GrandChild needs data from App, we’d normally pass props through Parent and Child — even if they don’t use them.
That’s messy and hard to maintain.

Context fixes this by providing a “global storage” for selected data.

🧩 How Context API Works

Context has 3 main parts:

Create Context

Provide Context value

Consume Context value

✨ 1. Create Context
import { createContext } from "react";

export const UserContext = createContext();

✨ 2. Wrap with Provider (give data)
import React, { useState } from "react";
import { UserContext } from "./UserContext";

const App = () => {
  const [user, setUser] = useState("Rahul");

  return (
    <UserContext.Provider value={{ user, setUser }}>
      <Home />
    </UserContext.Provider>
  );
};

export default App;


value is what you want accessible throughout your component tree.

You can pass multiple values using an object.

✨ 3. Consume Context
Using useContext Hook (most used)
import React, { useContext } from "react";
import { UserContext } from "./UserContext";

const Home = () => {
  const { user } = useContext(UserContext);

  return <h2>Welcome, {user}</h2>;
};

export default Home;

Output:
Welcome, Rahul

💥 Full Working Example (Most Common Pattern)
UserContext.js
import { createContext } from "react";

const UserContext = createContext();
export default UserContext;

App.js
import { useState } from "react";
import UserContext from "./UserContext";
import Home from "./Home";

function App() {
  const [user, setUser] = useState("Rahul");

  return (
    <UserContext.Provider value={{ user, setUser }}>
      <Home />
    </UserContext.Provider>
  );
}

export default App;

Home.js
import React, { useContext } from "react";
import UserContext from "./UserContext";

function Home() {
  const { user, setUser } = useContext(UserContext);

  return (
    <>
      <h1>User: {user}</h1>
      <button onClick={() => setUser("Amit")}>Change User</button>
    </>
  );
}

export default Home;

🧠 When Should You Use Context?

Use it when these things need to be shared globally:

✔ Authentication (user login data)
✔ Theme (dark/light mode)
✔ Language settings
✔ Cart data in e-commerce
✔ Global modals, alerts
✔ Global configs
❌ When NOT to Use Context

Avoid Context if:

❌ Data changes very frequently (use Redux or Zustand instead)
❌ You need very advanced state logic
❌ You have huge global states — may cause unnecessary re-renders

🚀 Bonus: Using Context with Custom Hook (Best Practice)
create a custom hook:
import { useContext } from "react";
import UserContext from "./UserContext";

export const useUser = () => useContext(UserContext);

then use it anywhere:
const { user } = useUser();


Cleaner and more reusable.

🎯 Final Summary
Feature	Meaning
createContext	Creates a context container
Provider	Gives global data to all children
useContext	Retrieves that global data
Fixes	Prop drilling problem
Use cases	Authentication, themes, languages, carts
