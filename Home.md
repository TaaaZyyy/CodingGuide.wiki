https://source.android.com/setup/code-style#treat-acronyms-as-words



・不適切な例外ハンドリング
　catchした例外を飲み込んで、固定メッセージをsystem.debugで出しているだけのものがあった。

　→ system.debugには、固定メッセージの他に、e.getStacktraceString()でも出力し、デバッグ効率を上げる。






# Apexコード簡略化
## クエリ
### SOQL for Loop

```
for(Opportunity opp : [SELECT Id,Name,CloseDate FROM Opportunity WHERE AccountId IN :Trigger.New]) {
```

### Where句内クエリ

```
for (Account a : [SELECT Id,Name FROM Account WHERE Id IN :Trigger.New AND Id NOT IN (SELECT AccountId FROM Opportunity)] {
```

## コレクション
### リスト追加 + sObject作成

```
 oppList.add(new Opportunity(Name=a.Name + ' Opportunity', StageName='Prospecting', CloseDate=System.today().addMonths(1), AccountId=a.Id)); 
```

### List、Set、Mapの初期化

```
List<String> testList = new List<String> {'hoge', 'huga'};
Set<String> testSet = new Set<String> {'hoge', 'huga'};
Map<String, String> testMap = new Map<String, String>{'key1' => 'hogeru', 'key2' => 'hugaru'}
// SObjectのListからMapを作る場合
Map<Id, Jugyouin__c> lastWcmSheetMap = new Map<Id, Jugyouin__c>( jugyouinList );
```

### コレクションのコンストラクタ

```
// これをつかえばクエリから直接Map、Setにできる
new Set<T>(List<T>)
new Map<ID,SObject>(List<SObject)
```

## null・空チェック

```
// == Null はあまり使いたくない（演算子が冗長）
// String  
String.isNotEmpty(str)

// ID
id  == null
// id型は空文字を許容しないため、nullだけ見れば良い

// List
// list.size() == 0 は避けたい
list == null ||  list.isEmpty()
クエリをそのままリストにした場合、サブクエリで子レコードを検索した場合、
対象レコードがないとき、nullではなくsize0のリストになる

// sObject
// == null、!= null を使う
```

## Metaデータの利用
### イテレータを使った項目への代入

```
if ( retirementApprovalUserIdSet != null ) {
			Integer  i  =  0;
			for ( Id approvalUserId  : retirementApprovalUserIdSet  ){
				// API参照名を設定
				String  apiFieldName  =  'RetirementApprovalPerson' + i + '__c';

				// 従業員に設定
				Jugyouin.put( apiFieldName, approvalUserId );
				i++;
			}
		}
```

