# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:

```js
const usersArray = [
  {
    id: 214,
    username: "Spongebob",
    password: "dandelion",
  },
  {
    id: 592,
    username: "Squidward",
    password: "clarinet",
  },
  {
    id: 723,
    username: "Patrick",
    password: "whoareyoupeople???",
  },
];

const usersObject = {
  Spongebob: {
    id: 214,
    username: "Spongebob",
    password: "dandelion",
  },
  Squidward: {
    id: 592,
    username: "Squidward",
    password: "clarinet",
  },
  Patrick: {
    id: 723,
    username: "Patrick",
    password: "whoareyoupeople???",
  },
};
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Array of Objects VS Object of Objects

If I were to use an **object of objects** for the users list, I would need to know the keys I'm looking for. In this case, the user object **key** is the same as the **username**. This means that if we try to find a certain user by their **username** the loop up would be almost instantaneous. However, if we try to look up the user by their **id**, we would need to know the user's **username** as well.

An **array of objects** is indexed (good for ordering). I can use a higher order function like `.find()` to iterate the array and look for a user by either their **username** or **id**.

### Why an Array of Objects would better?

I would choose an **Array of Objects** for the purpose of ordering my data and accessibility. An array is easier to work with when you need to sort, access, or display data.

The main tradeoff to this data structure is that when the data grows, the time it takes to look up an user increases as well, as I would have to check every elements until I find the element I'm looking for.

### Example

```js
//create function to look for id
const usersArray = [
  {
    id: 214,
    username: "Spongebob",
    password: "dandelion",
  },
  {
    id: 592,
    username: "Squidward",
    password: "clarinet",
  },
  {
    id: 723,
    username: "Patrick",
    password: "whoareyoupeople???",
  },
];

// I can acess data in the entire list using built-in methods
const userNames = usersArray.map((user) => user.username);
// ['Spongebob', 'Squidward', 'Patrick']
const patrick = usersArray.find((user) => user.id === 723);
```
