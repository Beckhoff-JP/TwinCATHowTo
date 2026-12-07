(section_plc_programming_solid)=
# 責務を分けたモジュール設計

オブジェクト指向プログラムにおいて、高い保守性、生産性を維持するための原則を述べたものとして、頭文字をとった[SOLID原則](https://ja.wikipedia.org/wiki/SOLID)という考え方があります。

この節では特に重要な、最初の文字Sを意味する、「単一責務の法則」について注目したいと思います。この原則が重要な理由は、IEC-61131-3の第2版と第3版の最も大きな違いが生ずる部分であるためです。

IEC-61131-3の第2版では、ファンクションブロックを用いることでいわゆるカプセル化までは対応できました。機能の振る舞いとデータを隠蔽してしまい、外部からは入出力変数でのみアクセスできる機能です。

この機能だけの問題としては、一つのファンクションブロックにどんどん機能を詰め込みがちになるという点です。最初に一つ必要な機能を実装した後に、どんどん運用によって機能追加の要求が来る。そんなときに、ファンクションブロック内に機能を追加していく実装をされていませんか？

このようにしてできたファンクションブロックはそのアプリケーションでしか通用しない特別なものになっているはずです。また違うアプリケーションを構築するのに、「あのとき作ったあの一部分の機能は同じなのにそのまま使えない・・・」なんてことが起こるでしょう。

たとえば次の図はモーションを動作させる、という抽象モデルを共通化したい場合の例です。

```{mermaid}
:caption: インターフェース実装例
:name: figure_motion_controller_class_diagram
classDiagram

class ITF_MotionActivity {
    <<interface>>
    result : HRESULT
    complete : BOOL
    execute()* BOOL
    halt()* BOOL
}

class ITF_AirCylinderParameter {
    <<interface>>
    target_position : UINT
}

class ITF_MotorParameter {
    <<interface>>
    position : LREAL
    velocity : LREAL
    acceleration : LREAL
    deceleration : LREAL
    jerk : LREAL
}

class FB_ServoMotor {
    position_initialize(position : LREAL)$ BOOL
}

class FB_AirCylinder {
    exhaust()$ BOOL
}

ITF_MotorParameter <|.. FB_ServoMotor

ITF_MotionActivity <|.. FB_ServoMotor
ITF_MotionActivity <|.. FB_AirCylinder

ITF_AirCylinderParameter <|.. FB_AirCylinder
```

このモデルにおいて、`ITF_MotionActivity` はすべての制御対象に共通のアクティビティとして定義されています。これを一元的に取り扱うことができるファンクションブロックが次の例です。

```{code} iecst
FUNCTION_BLOCK FB_UnifiedExecutor
VAR_INPUT
    iMotionActivity :  ITF_MotionActivity;
    bExecute : BOOL;
END_VAR
VAR_OUTPUT
    result : HRESULT;
END_VAR
VAR
    _step : UDINT;
END_VAR

CASE _step OF
    0:
        IF bExecute AND iMotionActivity <> 0 THEN
            result := S_OK;
            IF iMotionActivity.execute() THEN
                _step := 1;
            END_IF
        END_IF
    1:
        IF iMotionActivity.complete THEN
            IF iMotionActivity.result = S_OK THEN
                result := S_OK;
                _step := 0;
            ELSE
                _step := 9;
            END_IF
        END_IF
        IF NOT bExecute THEN
            IF iMotionActivity.halt() THEN
                result := S_FALSE;
                _step := 0;
            END_IF
        END_IF
    9:
        result := iMotionActivity.result;
        IF NOT bExecute THEN
            _step := 0;
        END_IF
END_CASE

```

エラー処理、実行状態のステート通知など一切定義していないシンプルな実装ですが、抽象型である `ITF_MotionActivity` を実装したファンクションブロックは、すべて `execute()` や `halt()` というメソッドや、`complete` や `result` というプロパティを持ちます。これを使って処理を実行します。

さて、このインターフェースを実装した具体的なファンクションブロックは、つぎのとおり実装します。これらを **具象モデル** と呼びます。この例のとおり、サーボモータにはサーボモータ固有のパラメータ管理インターフェース `ITF_MotorParameter`、エアシリンダにはエアシリンダ固有のパラメータ管理インターフェース `ITF_AirCylinderParameter` を実装しています。この点が両社違うことを覚えておいてください。

サーボモータ駆動軸制御用のファンクションブロック `FB_ServoMotor`
    : ```{code} iecst
      FUNCTION BLOCK FB_ServoMotor IMPLEMENTS ITF_MotionActivity, ITF_MotorParameter
      ```
エアシリンダ軸制御用のファンクションブロック `FB_AirCylinder`
    : ```{code} iecst
      FUNCTION BLOCK FB_AirCylinder IMPLEMENTS ITF_MotionActivity, ITF_AirCylinderParameter
      ```

また、それぞれのファンクションブロックには、どのインターフェースにも定義されていない固有のメソッドである、`position_initialize()` や、`exhaust()` が有ることを覚えておいてください。

## アップキャスト・ダウンキャスト

インターフェースという抽象レベルで処理を扱うと、その内部では具象レベル（何を実装したインターフェースか）により処理を分ける必要が出てくることがあります。例えば、{numref}`figure_motion_controller_class_diagram` の例では、サーボモータ制御オブジェクトにのみ、現在位置を0ポジションとする`position_initilize()` メソッドが用意されています。これはインターフェースに用意されたものではなく、`FB_ServoMotor` にしかない機能です。

そこで、`ITF_MotionActivity` という抽象レベル（上流）から、`FB_ServoMotor` という具象レベル（下流）へ型変換し、その型に与えられた`position_initialize()` を呼び出すため、 **ダウンキャスト** という処理を行います。

これを実現するのが `__QUERYPOINTER()` です。

```{code} iecst
VAR_INPUT
    iMotionActivity : ITF_MotionActivity; // 抽象型
END_VAR
VAR
    pServoMotor     : POINTER TO FB_ServoMotor; // 具象ファンクションブロックFB_ServoMotorへのポインタ
END_VAR

IF _QUERYPOINTER(iMotionActivity, pServoMotor) THEN // _QUERYPOINTER()の戻り値はダウンキャストに成功すればTRUE,失敗すればFALSE
    pServoMotor^.position_initialize(0);    // FB_ServoMotor 固有のオブジェクト処理
END_THEN

iMotionActivity.execute(); // 動作実行（インターフェースに用意された共通処理）
```

具象レベルから抽象レベルへ型変換するアップキャストは極めて簡単です。単に、インターフェース型へ代入するだけです。

```{code} iecst
VAR
    iMotionActivity : ITF_MotionActivity; // 抽象型
    pServoMotor     : POINTER TO FB_ServoMotor; // 具象ファンクションブロックFB_ServoMotorへのポインタ
    pAirCylinder    : POINTER TO FB_AirCylinder; // 具象ファンクションブロックFB_ServoMotorへのポインタ
END_VAR

iMotionActivity := pServoMotor^; // アップキャスト
iMotionActivity.execute();  // FB_ServoMotor.execute() を実行。

iMotionActivity := pAirCylinder^; // アップキャスト
iMotionActivity.execute();  // FB_AirCylinder.execute() を実行。
```

## クロスキャスト

SOLIDで提唱されているインターフェース分離の法則で示されているとおり、具象ファンクションブロックは責務に合わせてインターフェースを分離し、必要な機能を多重継承する設計が望まれます。このため、ある責務Aのために用意したインターフェースを処理中に、責務Bに用意されたメソッドやプロパティへアクセスする場合はどうなるでしょうか。

`__QUERYINTERFACE`を用いた個別サービスへのアクセス例を次に示します。まず、入力変数を通じて外部からファンクションッブロックのインターフェースポインタを受け取っています。この時に指定するデータ型は、共通インターフェースである`ITF_mover`です。

このインターフェースポインタを通して受け取ったファンクションブロックは、`ITF_mover`の機能しか使えません。ソフトリミット機能を使うため、インターフェース`ITF_move_limit`型の内部変数を宣言しておきます。

次に、`__QUERYINTERFACE`を使って、第一引数に外部から受け取った変換前の`ITF_mover`型の変数、第二引数にソフトリミット機能の`ITF_move_limit`型の内部変数を与えて、型変換を試みます。

この結果、TRUEが戻れば`ITF_move_limit`インターフェースは実装されていることがわかります。変換後の内部変数を通じて`ITF_move_limit`インターフェースのサービスを利用することができます。

```{code-block} iecst
FUNCTION_BLOCK FB_Executor 
VAR_INPUT
    iMotionActivity : ITF_MotionActivity; // FB_ServoMotorまたはFB_AirCylinderのいずれかを受け取り
END_VAR
VAR
    iServoMotorParameter : ITF_ServoMotorParameter; // サーボモータに関するパラメータインターフェース
    iAirCylinderParameter : ITF_AirCylinderParameter; // エアシリンダに関するパラメータインターフェース
END_VAR

IF __QUERYINTERFACE(iMotionActivity, iServoMotorParameter) THEN  // サーボモータパラメータ型に変換できたらこちら
    iServoMotorParameter.position := 500.0;
    iServoMotorParameter.velocity := 1500.0;
    iServoMotorParameter.acceleration := 700.0;
    iServoMotorParameter.deceleration := 700.0;
ELSIF __QUERYINTERFACE(iMotionActivity, iAirCylinderParameter) THEN  // エアシリンダパラメータ型に変換できたらこちら
    iAirCylinderParameter.target_position := E_CYL_POSITION.Push;
ELSE
    RETURN;
END_IF

// パラメータをセットした後に抽象型で実行
iMotionActivity.execute();
```




## __QUERYPOINTER(), __QUERYINTERFACE() を使うための準備

```{tip}
[本家InfoSysの__QUERYINTERFACEの説明](https://infosys.beckhoff.com/content/1033/tc3_plc_intro/2529176459.html?id=8921520647493442581)
```

ダウンキャスト、クロスキャストを使うには、全てのインターフェース実装する具象ファンクションブロックに、`__System.IQueryInterface`のインターフェースが含まれなければなりません。このため、すべての具象FBに実装を義務付けているインターフェースにおいいて、`__System.IQueryInterface` を継承しておくと、これを実装する全ファンクションブロックで実装されていることになります。

```{code} iecst
INTERFACE ITF_MotionActivity EXTENDS __System.IQueryInterface
```

これで、`ITF_MotionActivity`を実装した全てのファンクションブロックは、漏れなく`__QUERYINTERFACE`や`__QUERYPOINTER`関数による型変換機能を利用することができます。
