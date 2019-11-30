### Custom Hooks
- Remember, hooks are JS functions
- No specific signature
- I decide if it takes arguments and what it returns.
- Name should always start with 'use'.
- Just like built-in hooks: we can call useState and useEffect many times in one component, and they will be completely independent.


Example:
```js
function useFriendStatus(friendID) {
  const [isOnline, setIsOnline] = useState(null);

  // ...

  return isOnline;
}
```

How to use: just use it!
```js
function FriendListItem(props) {
  const isOnline = useFriendStatus(props.friend.id);

  return (
    <li style={{ color: isOnline ? 'green' : 'black' }}>
      {props.friend.name}
    </li>
  );
}
```

