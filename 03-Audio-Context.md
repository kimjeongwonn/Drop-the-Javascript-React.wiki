# Audio Context

모던 브라우저에서는 AudioContext(이하 AC) ~~객체 생성이 반드시 상호작용을 통해 생성되어야 한다.~~ 아무래도 사용자에게 임의로 소리를 재생시키지 못하도록 하는 접근성 관련 정책 때문인 듯 하다. 덕분에 로직이 많이 복잡해졌다. 특히 AC의 동작이 비동기로 동작하는 경우가 많아서 더 복잡해졌다.

> 삽질을 조금 많이 했는데 상호작용 없이도 인스턴스는 생성되지만 사운드를 재생할 때 상호작용이 필요한 것 같다. 그래서 일단 어플리케이션이 로딩되면 모든 노드를 생성하는 방향으로 바꿨다.

먼저 AC 인스턴스를 생성하고 가져오는 것 부터 생각 해 봤다. 일단 어플리케이션 전역에서 인스턴스는 단 하나여야 한다. 때문에 Context를 통해 내려보내는 것이 가장 좋을 것 같다. 그런데 현재 MusicContext의 크기가 너무 비대해 지고 있는 것 같아서 MusicContext → AudioContext → children 으로 데이터가 흐르게 만들었다.

### AudioContext.tsx

AudioContext를 전달해 주는 Context이다. 이름을 AudioContextContext로 지을 수는 없으니 그냥 AudioContext로 사용했다. 최초 마운팅 되면 AC인스턴스를 생성하고 fetch를 통해 wav파일들을 ArrayBuffer로 받아온다. 이후 ArrayBuffer를 AC의 `decodeAudioData` 메서드를 사용해서 AudioBuffer로 변환해준 다음 각 악기를 key로 하는 객체에 저장한다.

AudioBuffer를 저장하는 객체는와 AC인스턴스는 ref로 할당한다. 모두 렌더링에는 영향을 주지 않고 오직 사이드이펙트에서만 불러와지기 때문에 ref로 정하고 마운팅시에 비동기로 할당한다. 그렇기 때문에 마운팅단계에서 로딩을 넣어 사용자의 조작을 방지해야 한다.

마운팅시 바로 동작하는 비동기 코드는 아래와 같다

```tsx
interface audiosFetch {
	[key: string]: Promise<Response>
}

// 로딩 시작
(async () => {
      const list = await Promise.all(Object.values(audiosFetch));
      const arrayBufferList = await Promise.all<ArrayBuffer>(list.map(r => r.arrayBuffer()));
      const audioBufferList = await Promise.all<AudioBuffer>(
        arrayBufferList.map(a => audioContextRef.current.decodeAudioData(a))
      );
      audioBufferList.forEach(
        (value, index) =>
          (instDataRef.current[Object.keys(audiosFetch)[index] as keyof InstType] = value)
      );
			// 로딩 끝
    })();
```

먼저 Promise.all을 통해 객체에 악기이름이 key이고 악기wav파일의 url을 fecth하는 Promise가 value인 객체를 모두 처리하여 순서대로 배열에 담는다.

받아온 배열을 다시 arrayBuffer메소드를 사용해서 Promise.all 처리를 해주면 모든 res객체가 arrayBuffer로 변환되어 다시 배열에 담긴다.

해당 배열을 다시한 번 AC의 decodeAudioData 메서드를 통해 AudioBuffer로 만들어준다. 아래의 과정을 거쳐 AudioBuffer를 얻을 수 있다.

url → `fetch()` → Respones → `arrayBuffer()` → ArrayBuffer → `decodeAudioData()` → AudioBuffer

이렇게 구한 AudioBuffer들은 다시 해당 키에 매칭하여 `instDataRef` 객체에 담아 저장한다.

AudioBuffer 데이터는 바로 재생이 안되고 AC에서 `ceateBufferSource()`를 통해 BufferSourceNode를 만든 다음 buffer프로퍼티에 AudioBuffer를 할당하여 노드의 `start()`메서드를 호출해서 재생할 수 있다.

처음 생각은 각 Buffer를 모두 Node로 만들어 배열에 저장하고 필요할 때 마다 start()메서드를 호출해서 원하는 악기를 재생하려고 했지만, AC에서는 한 번 `start()`를 호출한 노드는 다시 `start()`가 불가능하다...! 때문에 재생하는 시점에서 Node를 생성해서 바로 `start()`를 호출해 주는 방법으로 처리했다. **한 번 재생된 Node가 메모리에서 바로 사라지는지 확인이 필요할 것 같다.**