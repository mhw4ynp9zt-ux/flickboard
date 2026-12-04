# Flickboard 実装計画
Spec: ../specs/2026-12-04-flickboard-design.md
- [ ] 1. CIで単体テストとAPKビルドを通す（.github/workflows/build.yml）
- [ ] 2. 配色・キー寸法（assets/themes）: 変更済み、実機未確認。キー影の描画（FlickKeyboardView.kt）
- [ ] 3. iPhone風の配列と記号面2ページ（assets/layouts, scripts/gen_*_layout.py）
- [ ] 4. 押下時拡大、候補一覧展開、空白長押しカーソル
- [ ] 5. 絵文字面（androidx.emoji2:emojipicker）
- [ ] 6. 打鍵音、自動大文字化、英語予測
- [ ] 7. 実機で50文の変換確認と辞書調整
