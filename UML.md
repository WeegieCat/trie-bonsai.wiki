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