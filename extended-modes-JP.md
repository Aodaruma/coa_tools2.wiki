coa_tools2 では、Edit Modes と呼ばれる、Blender のモードに対して機能を追加して編集することができるボタンがある。

![Edit Modes](imgs/screenshot01.png)

これらのボタンは、押すと特定の operator が実行され、cutout animation の編集が行いやすいようにビューの見た目が変わる。

Edit Shapekey, Edit Weights, (Edit Armature) については、Blender の各モードに対して見た目が変わるようになっていたり、追加で様々な便利機能が追加されるだけだが、Edit Mesh については、coa_tools 独自の機能として提供されており、このモードを経ないとメッシュを適切に編集することができない。

まず、これらの編集ボタンに対して、状態推移の点から仕様について説明する。

## Edit Mesh

Edit Mesh では、coa_base_sprite と呼ばれる頂点グループが保存されているメッシュを編集することができる。

coa_base_sprite は、画像をそのまま貼られた矩形メッシュが保存されている。メッシュが編集されていない状態である場合は、この coa_base_sprite が表示される仕組みになっている。

また、coa_base_sprite は、Edit Mesh 時には、編集されるメッシュとは別に画像を表示するためのバックグラウンドの機能を果たす。これによる、ユーザーは画像を直接確認しながらメッシュを編集することができる。

また、editmesh.py では、次のような operator が定義されている:

-   COATOOLS2_OT_ReprojectSpriteTexture
-   COATOOLS2_OT_GenerateMeshFromEdgesAndVerts
-   COATOOLS2_OT_DrawPolygon
-   COATOOLS2_OT_DrawContour
-   COATOOLS2_OT_PickEdgeLength
