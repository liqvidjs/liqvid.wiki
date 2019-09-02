# Authoring

## Forms
In order for a component to receive keyboard input, you need to disable the keyboard controls.
```tsx
function Form() {
  const player = useContext(Player.Context);
  const [value, setValue] = useState("Alice");
  const handler = useCallback((e: React.ChangeEvent<HTMLInputElement>) => setValue(e.target.value), []);

  return (
    <form>
      <input
        onBlur={player.resumeKeyCapture} onFocus={player.suspendKeyCapture}
        onChange={handler} value={value}/>
    </form>
  );
}
```