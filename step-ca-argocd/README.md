# step-ca Argo CD管理用マニフェスト

以前の手順のうち、稼働済みstep-caのDeployment、Service、DB接続ConfigMapをGitOps管理するためのセットです。PostgreSQL、既存CA、PVC、Secretを再作成しません。検証用NGINXは含みません。

## 構成

- `application.yaml`: Argo CD Application（手動同期）
- `manifests/`: Kustomizeで管理するDeployment、Service、ConfigMap
- NetworkPolicyは既存ルールや通信元の情報が手順書にないため含めていません。必要な通信元を確認したうえで別途追加します。

## 事前確認と置き換え

1. 対象クラスターとnamespaceを確認し、既存リソースを退避・比較します。秘密情報をGitに入れないでください。
   ```sh
   oc get deployment/step-ca service/step-ca configmap/step-ca-db-connection -n <namespace> -o yaml
   oc get pvc/step-ca-data secret/step-ca-passwords secret/step-ca-db secret/step-ca-artifactory-pull -n <namespace>
   ```
2. `application.yaml`の「要変更」を編集し、`manifests/step-ca.yaml`のイメージ2か所と`manifests/db-connection.yaml`の接続情報を**現在稼働中の設定と一致**させます。手順書から作成した雛形のため、CPU等も含め実機の変更をすべて反映してください。既存値と異なるまま同期すると設定変更やPod再起動が発生します。ConfigMapのPGSSLMODEは元手順と同じdisableです。実環境に合わせてください。
3. 既存PVC `step-ca-data`、Secret `step-ca-passwords`（`ca-password`, `provisioner-password`）、`step-ca-db`（`password`）、`step-ca-artifactory-pull`は対象namespaceに残します。元のCA鍵・設定・初期化マーカーを含むPVCとパスワードを引き継いでください。PVC・DBのバックアップを確認し、初期化済みのCAを作り直さないでください。
4. `manifests`を上記Applicationの`path`に対応するGitリポジトリへコミットします。認証が必要なGitはArgo CDへ事前登録し、AppProjectと権限が対象namespaceおよびリソースを許可していることを確認します。namespaceは事前に作成済みとします。
5. Argo CD画面でApplicationを登録するか、`oc apply -f application.yaml`を実行します。手動同期です。同期前にArgo CDのDiffで既存リソースとの差分と所有関係を確認し、競合する別のApplicationがないことを確認してください。想定外の差分があれば同期せず修正してください。
6. 手動同期後に`oc rollout status deployment/step-ca -n <namespace>`を確認し、元手順と同じ `step ca health` で疎通確認します。

## 運用上の注意

- Deployment適用の差分によってはPodが再起動します。元のRecreate・1 replica構成ではその間に発行が停止します。保守時間を調整してください。
- Argo CDでPVCやSecretは管理しません。Gitから再構築するには、別途それらの安全なバックアップ・復元が必要です。
- 自動同期・self-heal・自動pruneは無効です。障害時は既存手順で直接変更でき、復旧時は実環境とGitを照合してから手動同期します。Gitに未反映の直接変更は同期時に戻る可能性があります。
- PVCとSecretを他のArgo CD Applicationが管理している場合は、そのApplication側の削除・同期方針も確認してください。Applicationのfinalizerや手動prune、明示的削除による削除には注意してください。
- 実環境のOpenShiftやArgo CDへの適用・動作確認は行っていません。
