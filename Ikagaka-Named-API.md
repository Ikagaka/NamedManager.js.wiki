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