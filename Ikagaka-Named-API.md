# Ikagaka Named APIについて

Ikagaka Named API は WebBrowser ([DOM level 4](http://www.w3.org/TR/dom/), [ES6](http://wiki.ecmascript.org/doku.php?id=harmony:specification_drafts) 相当) 環境で伺かのシェルを描画するための API です。

Ikagaka Named API は SakuraScript のうち、 シェル描画に関係するものを取り出し API 化したものです。

Ikagaka Named API はベースウェアとシェル描画エンジンを分離し、疎結合にします。
ベースウェアとシェル描画エンジンを分離するで、従来のPNGシェルだけでなく、SVG シェルや 3D シェル、ロボットシェル、合成音声バルーンなどを作りやすくなります。

Ikagaka Named API は WebBrowser を動作環境とすることで移植性を高めています。Webブラウザだけでなく、[nw.js](https://github.com/nwjs/nw.js)や[atom-shell](https://github.com/atom/atom-shell)、[Apache Cordova](http://cordova.apache.org/)などを使うことにより、デスクトップ、タブレット、スマートフォンなどのあらゆるGUI環境で動作させることができます。


# 主な Named API と SakuraScript の対応表

| SakuraScript | Named API |
|----|----|
| \p[] | Named#scope(0):ScopeObject |
| \s[] | Named#scope().surface( surfaceId: number|string ):SurfaceObject |
| \i[] | Named#scope().surface().play( animationId: number ): void |
| \b[] | Named#scope().blimp( blimpId?: number ):BlimpObject |
| talk | Named#scope().blimp().talk( talk: string ):void |
| \n | Named#scope().blimp().br():void |
| \c | Named#scope().blimp().clear():void |
| \q[label, choiceId, ...] | Named#scope().blimp().choice( label: string, choiceId: string, args: string... ):void |

# 


# Ikagaka Named API 1.0 (Working Draft)

TypeScriptの型定義記法を利用しています。

## NamedManager


```typescript
declare class NamedManager {
  constructor();
  destructor(): void;
  materialize( shell: Shell, balloon: Balloon ): number;
  vanish( namedId: number ): void;
  named( namedId?: number ): NamedObject;
}
```

### NamedObject
```typescript
interface NamedObject {
  load(): Promise<NamedObject>;
  destructor(): void;
  scope( scopeId?: number ): ScopeObject;
  openInputBox( inputId: string, placeHolder?: string ): void;
  openCommunicateBox( placeHolder?: string ): void;
}
```

#### ScopeObject
```typescript
interface ScopeObject {
  surface( surfaceId?: number ): SurfaceObject;
  blimp( balloonSurfaceId?: number ): BlimpObject;
}
```

## Shell

Shellは各シェルライブラリが満たすべきAPI仕様です。
このAPI仕様を満たしていればIkagaka Named APIのシェル描画エンジンとして動作させることができます。

```typescript
declare class Shell {
  constructor( directory: { [filepath: string]: ArrayBuffer; } ): Shell;
  load(): Promise<Shell>;
  attatchSurface(element: HTMLElement, scopeId: number, surfaceId: number|string ): SurfaceObject;
}
```

### SurfaceObject
```typescript
interface SurfaceObject {
  talk(): void;
  yenE(): void;
  play( animationId: number, callback?: () => void ): void;
  stop( animationId: number ): void;
  bind( animationId: number ): void;
  unbind( animationId: number ): void;
}
```

## Balloon

Balloonクラスはバルーンシェルライブラリが満たすべきAPI仕様です。
このAPI仕様を満たしていればIkagaka Named APIのシェル描画エンジンとして動作させることができます。

```typescript
declare class Balloon {
  constructor( directory: { [filepath: string]: ArrayBuffer; } ): Balloon;
  load(): Promise<Balloon>;
  attatchBlimp(element: HTMLElement, scopeId: number, balloonSurfaceId: number ): BlimpObject;
}
```

### BlimpObject

一般的にバルーンサーフェスと呼ばれるものです。
BalloonSurfaceでは長くSurfaceと紛らわしいのでblimpという名前にしました。
異論は認めます。

```typescript
interface BlimpObject {
  talk(text: string): void;
  br( ratio?: number ): void;
  clear(): void;
  choice( label: string, choiceId: string, ...args: string[] ): void;
  choiceBegin( choiceId: string, ...args: string[] ): void;
  choiceEnd(): void;
  anchorBegin( anchorId: string, ...args: string[] ): void;
  anchorEnd(): void;
  location( x: number ): void;
  location( x: number, y: number ): void;
  marker(): void;
  showWait(): void;
}
```