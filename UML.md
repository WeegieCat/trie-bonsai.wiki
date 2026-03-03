## アーキテクチャ図

```mermaid 
graph TD
    %% --- ユーザー操作 ---
    User((👤 ユーザー)) -->|テキスト入力 / 設定調整| UI_Layer
    User -->|3Dシーンの操作| Canvas_Layer

    %% --- フロントエンド (Next.js) ---
    subgraph Client_App ["🖥️ フロントエンドアプリ"]
        direction TB

        %% 1. UIレイヤー
        subgraph UI_Layer ["🎨 UIオーバーレイ・レイヤー"]
            InputForm["📝 入力フォーム"]
            Controls["🎛️ Leva / カスタム・コントロール"]
            ExportBtn["💾 保存・共有ボタン"]
        end

        %% 2. 状態管理
        subgraph State_Manager ["🔄 状態管理 (Zustand)"]
            AppState["グローバル・ストア<br/>(単語、設定、カメラ)"]
        end

        %% 3. ロジック・エンジン
        subgraph Logic_Engine ["🧠 ロジック・エンジン (Pure TS)"]
            TrieClass["🌲 トライ木データ構造<br/>(挿入 / 探索)"]
            LayoutAlgo["📐 レイアウト・アルゴリズム<br/>(再帰的放射状 / 物理演算)"]
            Converter["⚙️ データ・コンバーター<br/>(木構造 → 平坦な配列)"]
        end

        %% 4. 3D可視化
        subgraph Canvas_Layer ["🧊 3Dシーン (React Three Fiber)"]
            R3F_Canvas[R3Fキャンバス]
            
            subgraph Scene_Graph ["シーン・オブジェクト"]
                Lights["💡 ライト ＆ 環境設定"]
                Cam["🎥 カメラ操作 (OrbitControls)"]
                
                subgraph Meshes ["盆栽メッシュ"]
                    Nodes["🔵 ノード・メッシュ<br/>(球体 / テキスト)"]
                    Edges["➖ エッジ・メッシュ<br/>(ライン / チューブ)"]
                end
                
                Effects["✨ ポストプロセス<br/>(ブルーム / 被写界深度)"]
            end
        end
    end

    %% --- バックエンド / 外部接続 ---
    subgraph Backend_Infra ["☁️ データの永続化 ＆ 共有"]
        URL_Param["🔗 URLクエリパラメータ<br/>(Base64エンコード)"]
        Supabase[("🗄️ データベース (Supabase / Firebase)")]
        Storage["🖼️ 画像ストレージ"]
    end

    %% --- 相互関係 ---
    %% UI -> State
    InputForm -->|更新| AppState
    Controls -->|更新| AppState

    %% State -> Logic
    AppState -->|再計算を実行| TrieClass
    TrieClass --> LayoutAlgo
    LayoutAlgo --> Converter

    %% Logic -> 3D
    Converter -->|Props: 座標・色情報| Meshes
    AppState -->|設定: ビジュアル設定| Scene_Graph

    %% 保存・共有フロー
    ExportBtn -->|1. スクリーンショットのキャプチャ| R3F_Canvas
    ExportBtn -->|2. 状態のシリアライズ| URL_Param
    ExportBtn -->|3. データの保存| Supabase
    R3F_Canvas -->|Blob形式に変換| Storage

    %% スタイル定義
    classDef ui fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef logic fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef three fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef back fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef state fill:#ffe0b2,stroke:#f57c00,stroke-width:2px;

    class UI_Layer,InputForm,Controls,ExportBtn ui;
    class Logic_Engine,TrieClass,LayoutAlgo,Converter logic;
    class Canvas_Layer,R3F_Canvas,Scene_Graph,Meshes,Nodes,Edges,Lights,Cam,Effects three;
    class Backend_Infra,URL_Param,Supabase,Storage back;
    class State_Manager,AppState state;
```

## ER図

```mermaid
erDiagram
    %% メインのテーブル：盆栽作品データ
    BONSAI {
        string id PK "UUID (一意のID)"
        string title "作品のタイトル"
        json tree_data "入力単語リスト (JSON形式)"
        json config_data "見た目の設定値 (JSON形式)"
        string image_url "R2ストレージの画像URL"
        int created_at "作成日時 (Unixタイムスタンプ)"
        int views_count "閲覧数 (オプション)"
    }

    %% ストレージとの関係性（概念的な紐付け）
    BONSAI ||--|| R2_BUCKET : "画像ファイルの格納先"
    
    %% 外部ストレージの定義
    R2_BUCKET {
        blob image_file "実際のPNG画像データ"
    }
```

## ユースケース図
```mermaid
graph LR
    %% Actor
    User((👤 ユーザー<br/>クリエイター/閲覧者))

    %% System Boundary
    subgraph System ["🌲 3D String Bonsai System"]
        direction TB
        
        %% --- Creation Nodes ---
        Create(盆栽を作成する)
        Input(単語を入力・編集する)
        Adjust("見た目を調整する<br/>(色・太さ・重力)")
        Interact("3D空間を操作する<br/>(回転・ズーム)")
        
        %% --- Sharing Nodes ---
        Share(保存・共有する)
        Download("画像をダウンロード<br/>(PNG保存)")
        Publish("ギャラリーに公開<br/>(Cloudflare保存)")
        CopyLink("URLをコピー<br/>(ステートレス共有)")
        
        %% --- Viewing Nodes ---
        Gallery(ギャラリーを見る)
        ViewOne(作品詳細を見る)

        %% --- Internal Dependencies ---
        %% Include relations (Base -> Included)
        Create -.->|&lt;&lt;include&gt;&gt;| Input
        Create -.->|&lt;&lt;include&gt;&gt;| Adjust
        Gallery -.->|&lt;&lt;include&gt;&gt;| ViewOne
        
        %% Extend relations (Extension -> Base)
        Download -.->|&lt;&lt;extend&gt;&gt;| Share
        Publish -.->|&lt;&lt;extend&gt;&gt;| Share
        CopyLink -.->|&lt;&lt;extend&gt;&gt;| Share
    end

    %% Actor Connections
    User --> Create
    User --> Interact
    User --> Share
    User --> Gallery

    %% Styling for oval shapes (Use Case look)
    classDef usecase fill:#e1f5fe,stroke:#01579b,stroke-width:2px,rx:20,ry:20;
    classDef actor fill:#fff,stroke:#000,stroke-width:2px;
    
    class Create,Input,Adjust,Interact,Share,Download,Publish,CopyLink,Gallery,ViewOne usecase;
    class User actor;
```

## シーケンス図
### 1. 💾 Save & Publish Flow (保存・公開フロー)
```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 ユーザー
    participant Client as 🖥️ クライアント (Next.js)
    participant API as ⚡ APIサーバー (Hono)
    participant R2 as 📦 ストレージ (R2)
    participant D1 as 🛢️ データベース (D1)

    Note over User, Client: 盆栽の作成完了

    User->>Client: 「保存・公開」ボタンをクリック
    
    rect rgb(240, 248, 255)
        Note over Client: 📸 画像生成プロセス
        Client->>Client: Canvas.toDataURL() で<br/>現在の見た目を画像化
        Client->>Client: JSONデータ (トライ木構造 + 設定)<br/>をシリアライズ
    end

    Client->>API: POST /api/bonsai<br/>(JSON + Base64画像データ)

    rect rgb(255, 243, 224)
        Note over API, D1: ☁️ サーバーサイド処理
        API->>API: バリデーション ＆ UUID生成
        
        par 並列実行 (高速化)
            API->>R2: PUT /images/{uuid}.png<br/>(画像を保存)
            R2-->>API: 成功 (200 OK)
        and
            API->>D1: INSERT INTO bonsai ...<br/>(メタデータ + 画像URLを保存)
            D1-->>API: 成功 (実行結果)
        end
    end

    API-->>Client: 200 OK (作成されたUUID)
    Client-->>User: 「保存しました！」トースト通知を表示
```

### 👀 Gallery View Flow (閲覧フロー)
```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 ユーザー
    participant Client as 🖥️ クライアント (Next.js)
    participant API as ⚡ APIサーバー (Hono)
    participant D1 as 🛢️ データベース (D1)
    participant R2 as 📦 画像ストレージ (R2/公開)

    User->>Client: ギャラリーページにアクセス

    Note over Client, API: 1. メタデータ一覧の取得
    Client->>API: GET /api/bonsai?limit=20
    API->>D1: SELECT * FROM bonsai<br/>ORDER BY created_at DESC
    D1-->>API: JSONレコード<br/>(id, title, image_urlなど)
    API-->>Client: JSONレスポンス

    Note over Client, R2: 2. 画像の遅延読み込み (Lazy Load)
    
    loop 各盆栽アイテムの表示ループ
        Client->>Client: <img>タグのレンダリング
        Client->>R2: GET https://pub-xxx.r2.dev/{uuid}.png
        Note right of R2: APIを経由せず<br/>CDNから直接配信
        R2-->>Client: 画像バイナリ
        Client-->>User: 画像を表示
    end
```
