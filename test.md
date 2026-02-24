Apple公式ドキュメントを調査しました。ご要件（企業としてADP登録済み、無料カスタムApp、ABMで組織ID制限配布）に基づいて整理します。

全体の流れ
大きく分けて 5つのフェーズ があります。 
フェーズ1：Xcode側の準備 
→ フェーズ2：App Store Connectでアプリレコード作成 
→ フェーズ3：メタデータ・配布設定 
→ フェーズ4：ビルドのアップロード 
→ フェーズ5：審査提出

フェーズ1：Xcode側の準備
Xcodeでアーカイブを作成し、App Store Connectにアップロードできる状態にします。
 Xcodeプロジェクトで以下が正しく設定されていることを確認してください。
Bundle ID はApp Store Connectのレ8コードと完全に一致する必要があり、アップロード後は変更不可です。
Signing & CapabilitiesでTeam（企業のADP組織）が正しく選択されていること、Distribution証明書（Apple Distribution）がプロビジョニングプロファイルに紐づいていることも必須です。
Version番号とBuild番号も設定しておきます。 
アーカイブは Xcode メニューの Product → Archive で作成し、Organizer から「Distribute App」→「App Store Connect」を選んでアップロードします。


フェーズ2：App Store Connectでアプリレコード作成
App Store Connect（appstoreconnect.apple.com）にログインし、「Apps」から「+」ボタン →「New App」でレコードを作成します。 レコード作成時に必要な情報：
項目	内容
プラットフォーム	iOS、macOS等を選択
App名	App Store上の表示名（2〜30文字）
Primary Language	デフォルト言語（日本語など）
Bundle ID	Xcodeプロジェクトと一致するもの
SKU	社内管理用のユニークID（英数字・ハイフン・ピリオド・アンダースコア使用可。作成後変更不可）
User Access	Full Access or Limited Access
作成後、アプリのステータスは「Prepare for Submission」になります。	

フェーズ3：メタデータと配布設定
3-1. App情報（App Information）
必須項目	説明
プライバシーポリシーURL	iOS/macOSアプリでは必須
カテゴリ	Primary Category（＋任意でSecondary）
年齢レーティング	コンテンツに応じた質問に回答して設定
コンテンツ権利	サードパーティコンテンツの権利を有しているかの宣言
3-2. バージョン情報（Platform Version Information）
必須項目	説明
スクリーンショット	1〜10枚（JPEG/PNG）。対象デバイスに応じたサイズが必要。iPhoneなら6.9インチ or 6.5インチサイズが必須
説明文（Description）	最大4,000文字
キーワード	最大100バイト
サポートURL	ユーザー向けサポートページ
著作権（Copyright）	例：「2026 株式会社〇〇」
バージョン番号	App Storeに表示されるバージョン
リリース設定	手動リリース / 自動リリース / 指定日以降に自動リリース から選択
3-3. App Review情報（審査チーム向け）
項目	説明
連絡先（名前・メール・電話番号）	審査チームが問い合わせる際の担当者情報（必須）
メモ（Notes）	テスト方法やアプリ固有の設定など（最大4,000バイト）
デモアカウント	ログインが必要なアプリの場合、ユーザー名・パスワード
重要： カスタムAppで機密データを含む場合、審査チーム用のサンプルデータと認証情報を必ず提供してください。審査チームがアプリを実際に操作できない場合、リジェクトされます。	
3-4. 価格設定（Pricing）
無料アプリの場合、Pricing and Availability セクションで価格を「0（Free）」に設定します。有料Appの契約（Paid Apps Agreement）を結んでいなくても無料なら問題ありません。
3-5. 配布方法の設定（最重要ポイント）
ここがご要件の核心です。「Pricing and Availability」→「App Distribution Methods」セクションで設定します。 「Private」を選択してください。 設定手順は以下のとおりです。
1. Apps → 対象アプリを選択
2. サイドバーの「Pricing and Availability」をクリック
3. 「App Distribution Methods」セクションで 「Private」 を選択
4. 「Type」で 「Organization ID」 を選択
5. 配布先組織の Organization ID を入力（複数組織に配布する場合は複数入力可能）
6. 右上の「Save」をクリック ⚠️ 超重要な注意点： 一度承認されると配布方法（Public/Private）は変更できません。PrivateからPublicに変更する場合、新しいアプリレコードを作成してバイナリを再提出する必要があります。必ず提出前に正しく設定してください。

必要な「組織ID」の確認方法
配布先のABM管理者に以下の手順でOrganization IDを確認してもらってください。
1. Apple Business Manager（business.apple.com）に管理者アカウントでサインイン
2. サイドバー下部の自分の名前をクリック →「環境設定（Preferences）」を選択
3. 「登録情報（Enrollment Information）」をクリック
4. 「組織情報（Organization Information）」の最初のセクションにOrganization IDが表示される このIDをApp Store Connectに入力します。

フェーズ4：ビルドのアップロード
Xcode、Transporter、altool のいずれかでアップロードできます。一般的にはXcodeの Organizer 経由が最も簡単です。 アップロード後、Appleのシステムで処理が行われ、完了するとメールが届きます。処理完了後にApp Store Connectのバージョンページの「Build」セクションでビルドを選択できるようになります。
フェーズ5：審査に提出
1. Apps → 対象アプリ → サイドバーで提出するバージョンをクリック
2. Buildセクションで正しいビルドが選択されていることを確認
3. 右上の 「Add for Review」 をクリック（新規サブミッション作成 or 既存ドラフトに追加）
4. ステータスが「Ready for Review」に変わる
5. 「Submit for Review」 をクリック
6. ステータスが「In Review」に変わり、審査開始

必要な情報チェックリスト（まとめ）
事前に用意するもの：
* Bundle ID（Xcodeプロジェクトと一致）
* SKU（社内管理用ID）
* アプリ名（2〜30文字）
* 説明文（最大4,000文字）
* キーワード（最大100バイト）
* スクリーンショット（対象デバイスサイズごとに1〜10枚）
* プライバシーポリシーURL
* サポートURL
* 著作権表記
* 年齢レーティング回答
* App Review担当者の連絡先（名前・メール・電話番号）
* デモアカウント（ログイン必要な場合）
* 審査用メモ（機密データがある場合のサンプルデータ含む）
* 配布先のOrganization ID（ABM管理者から取得） ABM側で配布する際に必要なもの： 承認後、ABMの「カスタムApp」セクションにアプリが表示されます。ABM管理者がMDM（モバイルデバイス管理）または引き換えコードを通じてユーザーの端末にアプリを配布できます。

何か特定のステップについてさらに詳しく知りたい部分はありますか？
