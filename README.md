async function getUsers() {

  const response = await fetch("https://jsonplaceholder.typicode.com/users");

  const users = await response.json();

  return users;

}

async function createUser(userObj) {

  const response = await fetch("https://jsonplaceholder.typicode.com/users", {

    method: "POST",

    headers: {

      "Content-Type": "application/json"

    },

    body: JSON.stringify(userObj)

  });

  const createdUser = await response.json();

  return createdUser;

}

async function demo() {

  const users = await getUsers();

  console.log(users[0].name);

  const newUser = await createUser({

    name: "Alex",

    email: "alex@example.com"

  });

  console.log(newUser);

}

demo();
