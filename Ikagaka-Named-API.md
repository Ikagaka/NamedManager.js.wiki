# Ikagaka Named APIについて

Ikagaka Named API は SakuraScript のうち、 シェル描画に関係するものを取り出し API 化したものです。
Ikagaka Named API はベースウェアとシェル描画エンジンを分離し、疎結合にします。
これにより、従来のPNGシェルだけでなく、SVGシェルやMMDシェルなどを実装しやすくなります。

# Named API 1.0 と SakuraScript の対応表

一部です。

| SakuraScript | Named API |
|----|----|
| \p[] | Named#scope(0):ScopeObject |
| \s[] | Named#scope().surface( surfaceId: number|string ):SurfaceObject |
| \i[] | Named#scope().surface().play( animationId: number ): void |
| \b[] | Named#scope().blimp( blimpId: number? ):BlimpObject |
| talk | Named#scope().blimp().talk( talk: string ):void |
| \n | Named#scope().blimp().br():void |
| \c | Named#scope().blimp().clear():void |
| \q[label, choiceId, ...] | Named#scope().blimp().choice( label: string, choiceId: string, args: string... ):void |


# Ikagaka Named API 1.0 (Working Draft)

## NamedObject
```typescript
interface NamedObject {
  destructor(): void;
  scope(scopeId?: number): ScopeObject;
  openInputBox(id: string, placeHolder?: string): void;
  openCommunicateBox(placeHolder?: string): void;
}
```

## ScopeObject
```typescript
interface ScopeObject {
  surface(surfaceId?: number): SurfaceObject;
  blimp(blimpId?: number): BlimpObject;
}
```

## SurfaceObject
```typescript
interface SurfaceObject {
  destructor(): void;
  render(): void;
  talk(): void;
  yenE(): void;
  play(  animationId: number, callback?: () => void): void;
  stop(  animationId: number): void;
  bind(  animationId: number): void;
  unbind(animationId: number): void;
}
```


## BlimpObject
```typescript
interface BlimpObject {
  talk: (text: string) => void;
  clear: () => void;
  br: () => void;
  choice: (text: string, id: string) => void;
  anchorBegin: (id: string) => void;
  anchorEnd: () => void;
}
```