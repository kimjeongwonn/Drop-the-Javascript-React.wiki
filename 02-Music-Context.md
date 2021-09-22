# MusicContext

```tsx
interface MusicContextInterface {
  music: MusicRow[];
  bpm: number;
  playing: boolean;
  beat: number;
}
```

### `music`

```tsx
interface MusicRow {
  inst: InstType;
  notes: boolean[];
}
```

악보를 배열로 저장하는 상태이며 행을 배열로 관리하며 각 행마다 재생해야 하는 악기의 이름을 담은 `inst`프로퍼티와 각 열이 활성화 되어있는지 여부를 저장하는 `notes`배열을 갖는다.

### `bpm`

재생할 때 bpm을 `number`로 저장한다

### `playing`

현재 재생중인지 여부를 `boolean`으로 저장한다

### `beat`

화면에 표시하는 beat의 수(악보의 column갯수)를 저장한다. `beat`에 따라 `music`의 상태도 변경된다.

전역 상태를 하위 컴포넌트로 뿌려주는 Context이며 `value`를 통해 전역상태를 전달한다. 각 상태의 값과 setState 함수를 전달하는데 useMemo를 사용해서 전역상태가 변경 될 때만 Provider의 props가 변경되도록 했다. useMusic hook을 만들어 Context의 value를 사용할 수 있도록 한다.

beat를 변경 할 때에는 beat 상태 변경 뿐만 아니라 music의 상태도 변경해야 하기 때문에 changeBeat라는 함수를 별도로 만들어서 내부에서 두 상태에 대한 setState가 일어나도록 한다

아래와 같이 Provider 컴포넌트를 설계했다

```tsx
export default function MusicProvider({ children }: Props): ReactElement {
  const [bpm, setBpm] = useState<number>(150);
  const [playing, setPlaying] = useState<boolean>(false);
  const [beat, setBeat] = useState<number>(16);
  const [music, setMusic] = useState<MusicRow[]>(() => {
    return [
      { inst: 'drum', notes: new Array(beat).fill(false) },
      { inst: 'cymbal', notes: new Array(beat).fill(false) },
      { inst: 'high-tom', notes: new Array(beat).fill(false) },
      { inst: 'opened-hihat', notes: new Array(beat).fill(false) }
    ];
  });
  const changeBeat = useCallback(
    newBeat => {
      if (newBeat < beat) {
        setMusic(
          music.map(row => {
            return { ...row, notes: [...row.notes].slice(0, newBeat) };
          })
        );
      }
      if (newBeat > beat) {
        setMusic(
          music.map(row => {
            return { ...row, notes: [...row.notes, ...new Array(newBeat - beat).fill(false)] };
          })
        );
      }
      if (newBeat === beat) {
        return;
      }
      setBeat(newBeat);
    },
    [beat]
  );
  const contextValue = useMemo(
    () => ({
      music,
      setMusic,
      bpm,
      setBpm,
      playing,
      setPlaying,
      beat,
      changeBeat
    }),
    [music, bpm, playing, beat]
  );
  return <MusicContext.Provider value={contextValue}>{children}</MusicContext.Provider>;
}
```