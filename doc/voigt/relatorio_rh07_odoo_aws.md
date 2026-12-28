# RH-07 · Documentos admissionais no Odoo e armazenamento persistente na AWS

**Metalúrgica Voigt · Kezpo Solutions · 28/12/2026**  
**Escopo**: análise do código e da infraestrutura, desenho de implementação, plano de migração, recuperação e aceite.

## 1. Decisão recomendada

**Usar o filestore nativo do Odoo com o PVC EBS existente no piloto.** A implantação documentada já monta um EBS gp3 criptografado em `/var/lib/odoo`. O usuário continua enviando e baixando arquivos pelo Odoo, e a aplicação opera sobre um diretório Linux. Isso já atende à transparência solicitada. A primeira entrega depende de confirmar o volume em uso, validar persistência e restauração e implementar o fluxo de documentos no addon.

**Adotar EFS Regional se for necessário montar o mesmo filestore em nós de zonas diferentes ou em múltiplas réplicas.** O Pulumi já descreve boa parte da infraestrutura de EFS. A integração precisa usar o cluster e a VPC efetivos e adaptar o runbook de atualização antes da virada. Manter uma réplica durante a troca. Alta disponibilidade do filestore, do banco e da aplicação são decisões distintas. Para ampliar réplicas, validar sessões, cron, websocket, ingress e estratégia de atualização em um ensaio separado.

| Opção | Encaixe neste projeto | Limite operacional |
| --- | --- | --- |
| EBS gp3 + CSI | Caminho documentado do piloto. Usa o mesmo PVC e o mesmo código do addon. | `ReadWriteOnce` limita a montagem de leitura/escrita a um nó por vez, e o volume pertence a uma AZ. A recuperação em outra AZ exige criar volume nessa AZ a partir de snapshot e religar o PV. |
| EFS Regional + CSI | NFS gerenciado com diretório compartilhado, montável em AZs com rede configurada. Access Point por ambiente. | Custos de armazenamento, acesso a tiers, throughput e backup. Depende de rede, identidade POSIX e política de montagem. |
| S3 | Destino opcional para cópias de backup ou um projeto futuro com backend de objetos dedicado. | Para o caminho ativo, o código da Voigt usa operações de filesystem como `os.replace`, diretórios e coleta de órfãos. A semântica do cliente e do backend teria de ser validada sob carga e falhas antes de mudar esse contrato. |

Fontes: [Amazon EBS no EKS](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) · [Amazon EFS no EKS](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html) · [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) · [Preços do EFS](https://aws.amazon.com/efs/pricing/).

## 2. Estado comprovado e lacunas

| Frente | Evidência | Implicação |
| --- | --- | --- |
| Código Odoo | `main` local e histórico GitHub com HEAD `75ff4e0186cb`, merge da linha Odoo 20.0. Manifesto Voigt `20.0.1.1.55`. | A documentação pública 19.0/saas foi cruzada com o código efetivo 20.0 do fork. Validar a versão e o digest efetivamente implantados antes de rodar comandos de upgrade. |
| Histórico do addon | `74b1e3480cf` documenta workflows e modelos. `7e1dcbc14c8` valida empresa da vaga e do candidato. `67dfdee0b6d` atualiza o guia. A RH-07 referencia `ebdb945` e `67dfdee` para o catálogo e procedimentos. | As mudanças de RQ 006, RQ 078 e RQ 052 e a documentação são evidências de fluxo e conferência. A emissão versionada de documentos e o tratamento de evidências ainda requerem implementação. |
| Addon atual | `voigt.applicant.document` implementa RQ 052, tem estados, conferente, data, motivo de dispensa e `attachment_id` para `ir.attachment`. `voigt.applicant.document.template` é um modelo de checklist por perfil. O formulário do candidato exibe o checklist e suas ações. | O campo relacional é um ponto de integração. Ainda é preciso validar/criar o vínculo real do anexo com o registro protegido, o envio de arquivo, a substituição e os perfis. O template de checklist serve para requisitar documentos e o catálogo de emissão precisa de revisão aprovada e histórico. |
| Deploy AWS documentado | Repositório de infraestrutura em `3d7dac9`. Relatório de manutenção registra EKS `voigt-odoo` em `us-east-2`, uma réplica e PVC EBS `odoo-filestore` em `Bound`. O último estado do relatório de manutenção indica 1.37 e nós em três AZs. O provisionador declara gp3 RWO, 20 GiB e criptografia. | Os nós em três AZs não tornam o EBS multi-AZ. Verificar uso, AZ e política de recuperação reais. O relatório de 10/12 registrava addon presente na imagem e ainda sem instalação no banco naquele momento. |
| EFS no IaC | `pulumi/voigt/src/index.ts` declara EFS com KMS, mount targets em sub-redes privadas, NFS 2049 e output `efsFileSystemId`. A automação do deploy documentado usa `provisionar-odoo-eks-voigt.sh` e EBS. | O código Pulumi sozinho não comprova EFS provisionado nem em uso. Reconciliar os proprietários e a VPC do cluster. A rotina `atualizar-odoo-eks-voigt.sh` espera um ID `vol-…` e faz snapshot EBS. Ela precisa de um ramo EFS antes de qualquer mudança de backend. |

Fontes: [Repositório Odoo](https://github.com/Kezpo-Solutions-Br/voigt-erp-by-odoo) · [Commits da main](https://github.com/Kezpo-Solutions-Br/voigt-erp-by-odoo/commits/main/) · [Addon no commit auditado](https://github.com/Kezpo-Solutions-Br/voigt-erp-by-odoo/tree/75ff4e0186cb6935e31d3d8ffc6f11e9b956e796/addons/voigt_hr_recruitment) · [Infraestrutura Voigt](https://github.com/Kezpo-Solutions-Br/voigt-infrastructure) · [Relatório de deploy](https://github.com/Kezpo-Solutions-Br/voigt-infrastructure/blob/main/pulumi/voigt/docs/relatorio-deploy-odoo-eks-2026-12-10.md) · [Relatório da manutenção EKS](https://github.com/Kezpo-Solutions-Br/voigt-infrastructure/blob/main/pulumi/voigt/docs/relatorio-atualizacao-versao-eks-2026-12-18.md).

### Checagem ao vivo em 28/12/2026

O contexto Kubernetes da conta Voigt confirmou servidor **EKS 1.37.1**, nós em `us-east-2a/b/c`, Deployment `odoo` com **1/1**, mount **`/var/lib/odoo`** gravável e PVC **`odoo-filestore`** `Bound` em **gp3, 20 GiB**. O PV usa **Amazon EBS, ext4, ReadWriteOnce**, está vinculado à **`us-east-2c`**, tem política de recuperação **`Delete`** e referencia o mesmo volume do relatório de 10/12, que registrou criptografia. A exclusão do PVC é, portanto, um risco concreto a tratar na RH-07.6. A identidade KMS e a criptografia do volume no EC2 não foram reconfirmadas nesta sessão.

Uma consulta em transação somente de leitura no banco `odoo` confirmou `base` instalado e **`voigt_hr_recruitment` instalado na versão `20.0.1.1.55`**, sem parâmetro explícito para `ir_attachment.location`. Vale o padrão `file`. Para a próxima versão do addon nesse banco, o caminho é **upgrade**, após validação em homologação. O teste de persistência com um documento ficou como critério do piloto.

Há um objeto `CSIDriver` de EFS no Kubernetes. A inspeção de Deployments e DaemonSets retornou os componentes EBS e nenhum componente identificado como EFS. Confirmar o estado e o proprietário desse registro antes de instalar ou adotar o add-on EFS. A reautenticação de AWS Core permitiu consultar documentação e testar a identidade, mas as duas conexões usadas na checagem de recursos apontaram para contas distintas da que consta no projeto. O AWS Context retornou acesso negado. O inventário do EFS gerenciado e o estado da stack Pulumi seguem para confirmação na conta efetiva. A montagem ativa do Odoo e o módulo instalado foram verificados pelo acesso local ao Kubernetes da Voigt.

## 3. Como o Odoo persiste os arquivos

O browser envia o documento ao Odoo. A aplicação cria um `ir.attachment` no PostgreSQL, com nome, tipo, tamanho, checksum e vínculo a um registro pelo par `res_model` e `res_id`. Por padrão, o binário vai para `<data-dir>/filestore/<banco>/<prefixo>/<hash>`, referenciado por `store_fname`. A localização configurada como `db` usa `db_datas` para os binários. Há também registros de URL. O nome que o RH vê vem do registro do anexo. A nomenclatura interna e a coleta de arquivos sem referência pertencem ao Odoo.

A imagem Voigt usa UID/GID `10001:10001` e inicia com `--data-dir=/var/lib/odoo`. Para o banco cujo nome efetivo seja `odoo`, o caminho dos binários é `/var/lib/odoo/filestore/odoo`. O volume também abriga as sessões em `/var/lib/odoo/sessions`. A persistência de anexos vale para todos os apps que usam o filestore daquela base. A separação entre Voigt e Gimetal na mesma base é responsabilidade do Odoo. Um Access Point por ambiente isola diretórios do ambiente, enquanto regras por empresa controlam acesso aos registros e anexos.

Uma troca EBS → EFS conserva o caminho e os valores de `store_fname`. Já uma troca DB → file é uma migração global diferente. Inventariar ambos os tipos de armazenamento e deixar o conteúdo existente onde está até haver requisitos e plano aprovados. Evitar operações diretas de criação, renomeação ou limpeza de arquivos no filestore. Arquivos órfãos e anexos compartilhando o mesmo binário exigem que a limpeza siga o ciclo de vida do ORM.

Fontes: [Código do ir.attachment](https://github.com/Kezpo-Solutions-Br/voigt-erp-by-odoo/blob/75ff4e0186cb6935e31d3d8ffc6f11e9b956e796/odoo/addons/base/models/ir_attachment.py) · [Entrypoint](https://github.com/Kezpo-Solutions-Br/voigt-erp-by-odoo/blob/75ff4e0186cb6935e31d3d8ffc6f11e9b956e796/docker/odoo-entrypoint.sh) · [CLI Odoo](https://www.odoo.com/documentation/19.0/developer/reference/cli.html).

## 4. Implementação no Odoo

Trabalhar em `addons/voigt_hr_recruitment`, começando em uma base isolada com dados sintéticos. Entregar uma fatia vertical com um modelo real aprovado pelo RH/DP, antes de implementar os demais.

### 4.1 Aprovar catálogo, papéis e origens

1. Partir de RH-07.1 e RH-07.2. Em RH-07.4, confirmar a versão oficial do manual e do organograma, as RQ-076 por cargo, a TAB 01, a origem das planilhas e os formulários vigentes com RH, DP e Qualidade, em alinhamento com RH-06.
2. Registrar por documento: código, revisão, dono, empresa, cargo/etapa, origem de cada campo, obrigatoriedade, classificações de acesso e retenção, tipo de emissão e tratamento de exceções. Separar a função de RQ 052 como checklist da decisão de quais formulários gerar efetivamente.
3. Acordar papéis para edição, conferência, emissão e consulta. Usar a regra empresarial vigente como base. Confirmar se RH e DP precisam de permissões distintas e se dados ocupacionais exigem grupo específico. Documentar o que a gestão pode ver, por exemplo a situação do checklist sem o binário, quando aprovado.

### 4.2 Upload e evidência do checklist

1. Em `models/voigt_applicant_document.py`, reutilizar o registro da linha existente. Incluir um fluxo de upload controlado no formulário de candidatura ou em wizard dedicado. Usar o nome do arquivo como metadado e uma criação ORM de `ir.attachment` vinculada à linha. O identificador vem do registro autorizado no servidor. Validar `type='binary'`, `public=False`, `res_model='voigt.applicant.document'`, `res_id` igual ao item e a empresa do candidato; impedir associação arbitrária a um anexado de outro registro ou empresa. Usar os helpers de upload e campos compatíveis com a revisão 20.0 em execução.
2. Coordenar validações de tamanho e tipo permitido no formulário, servidor e proxy/ingress. Validar o conteúdo, por exemplo PDF e imagens nas famílias aprovadas, independentemente da extensão, e aplicar a política acordada para varredura e arquivos rejeitados. Não usar a pasta compartilhada como ponto de entrada para arquivos enviados fora do ERP.
3. Proteger `create`, `write`, `unlink` e ações RPC. A ação deve verificar acesso ao item e perfil, e os campos protegidos também precisam de validação na escrita direta. Manter as transições RQ 052 existentes. Se a evidência passar a ser requisito para verificar determinado item, aplicar a configuração por tipo e reconciliar os casos históricos. Substituição pós-verificação exige revisão justificada, nova verificação e trilha. Considerar a concorrência e evitar duas substituições simultâneas com gravação inconsistente.
4. Revisar `security/ir.access.csv` e `security/voigt_hr_recruitment_security.xml`. A regra atual do checklist permite candidatos da empresa ativa e candidatos sem empresa. Para documentos admissionais, definir e testar a política para legados sem empresa antes de permitir upload ou download. Testar regras no Odoo e na rota nativa de download, incluindo acesso direto com usuário de outra empresa, anônimo e sem grupo. Não usar token público nem registrar conteúdo ou dados pessoais nos logs. Evitar disponibilizar o arquivo por seguidores do chatter ou notificações. Acompanhar auditoria de upload/substituição/emissão e, se exigida, leitura/download com mecanismo testado.
5. Para anexos legados, inventariar a associação existente. Preencher vínculos por ORM em lotes auditáveis somente com proveniência inequívoca. Se um anexo é compartilhado ou ligado a outro registro legítimo, preservar o vínculo original e tratar a cópia ou a exceção conforme aprovação. Fazer prévia somente de leitura, contar exceções e usar migração reexecutável. Testar upgrade de banco antigo.

### 4.3 Emissão documental versionada

1. Criar no addon um modelo de revisão para os **documentos emitíveis**, com código, empresa, escopo por cargo/etapa, versão e vigência, estado de aprovação, mapeamento e referência de relatório. Um registro de emissão associa admissão/candidato, revisão, autor, data, origem dos dados, motivo de reemissão e anexo. Minimizar os dados de origem versionados. Deixar o catálogo RQ 052 servir à conferência de documentos solicitados.
2. Cadastrar `ir.actions.report` e templates QWeb aprovados em `reports/`, e carregar XML/ACL no manifesto. Fixar idioma, empresa e layout conforme o modelo aprovado. Se o código precisar renderizar o PDF em um fluxo transacional, confirmar a assinatura do motor de relatório no checkout e chamar o serviço sob a autorização de negócio.
3. A ação **Emitir documento** verifica papel, empresa, estágio, revisão vigente e campos obrigatórios antes de renderizar. Se faltar um campo, informar ao usuário o que corrigir e não criar emissão final. Gerar o PDF, persistir como `ir.attachment` privado da emissão e gravar os metadados no mesmo fluxo do ORM. Evitar commits manuais e deixar falhas reverterem os registros. Configurar restrição de unicidade para a identidade de uma tentativa lógica e tratar concorrência/repetição. Uma reemissão autorizada gera versão de saída separada com justificativa e preserva o PDF anterior.
4. Alterar materiais de interface, traduções e manifesto. Para mudança de schema ou saneamento, subir a versão do addon e preparar migração no padrão do projeto. Importar modelos aprovados de modo controlado e deixar os pendentes indisponíveis para emissão. Manter fixtures sintéticas e sem dados reais no Git.
5. Cobrir upload, versão aprovada, reemissão, campo faltante, falha de renderização, ACL e isolamento de empresas. Estender `tests/test_voigt_recruitment.py` para regressões do checklist e dos avanços automáticos. Exercitar a instalação e o upgrade em bases de teste distintas. No checkout local, exemplo para uma base descartável e PostgreSQL já configurado no ambiente:

```bash
python odoo-bin -c "$ODOO_CONF_HML" -d "$DB_TESTE_RH07" \
  -i voigt_hr_recruitment --test-enable --stop-after-init \
  --test-tags /voigt_hr_recruitment
```

Para upgrade, restaurar primeiro uma base de homologação compatível e substituir `-i` por `-u` na execução única. Confirmar se `ir.module.module` indica instalado e qual versão está no banco. Na AWS, preferir Job de manutenção com a mesma imagem por digest, conexão com RDS, Secret e volume do Odoo, durante janela sem escritores. A imagem coloca as opções fixas do servidor antes dos argumentos e cria `/tmp/odoo.conf`. Testar os subcomandos com o entrypoint adequado, usando diretamente `python /opt/odoo/odoo-bin` quando necessário e configuração segura disponível no Job. Uma atualização somente de imagem não instala nem atualiza automaticamente o addon. Reversão de imagem após migração de schema depende de compatibilidade ou restauração coordenada.

Fontes: [Segurança do ORM](https://www.odoo.com/documentation/19.0/developer/reference/backend/security.html) · [Relatórios QWeb](https://www.odoo.com/documentation/19.0/developer/reference/backend/reports.html) · [CLI de testes e administração](https://www.odoo.com/documentation/19.0/developer/reference/cli.html).

## 5. Caminho A · Colocar o piloto no EBS existente

1. **Confirmar o ambiente.** Compare conta, região, contexto, namespace, digest e nome do banco com o runbook. Use o perfil autorizado. Comandos de inspeção, após selecionar o contexto Voigt:

```bash
kubectl config current-context
kubectl -n odoo get deploy odoo -o wide
kubectl -n odoo get pods,pvc -o wide
kubectl get storageclass gp3 -o yaml

pv_name=$(kubectl -n odoo get pvc odoo-filestore -o jsonpath='{.spec.volumeName}')
test -n "$pv_name" && kubectl get pv "$pv_name" -o yaml
kubectl -n odoo exec deploy/odoo -c odoo -- sh -c \
  'id && df -h /var/lib/odoo && test -w /var/lib/odoo'
```

   Confirme `ebs.csi.aws.com`, `Bound`, o `volumeHandle`, a zona em `nodeAffinity`, a criptografia no EC2, o espaço usado e a montagem que aparece no Deployment. O default de `StorageClass` sem `reclaimPolicy` explícita é `Delete` para provisionamento dinâmico. Verifique o PV real. Para proteger o volume usado no projeto, registre `Retain` no IaC para novos volumes e ajuste explicitamente o PV existente se a política aprovada exigir. Alterar a StorageClass por recriação ou adotar classe nova exige planejamento próprio e não altera automaticamente o PV atual.
2. **Medir e ajustar.** Dimensione por anexos existentes, tamanho médio e máximo, admissões por mês, retenção, outros apps, backups, I/O e reserva de capacidade. Se precisar expandir, confira `allowVolumeExpansion` e suporte do driver e siga o procedimento de expansão do PVC. Projete janelas de manutenção compatíveis com uma réplica e uma AZ.
3. **Validar ponta a ponta em homologação.** Faça upload de um PDF sintético pelo addon, emita um modelo aprovado e baixe ambos. Registre a integridade e teste a recriação do pod. Repita para a matriz de permissões. Em pod de homologação, avalie o máximo de upload aprovado, capacidade do proxy e erros úteis ao usuário.
4. **Concluir backup e piloto.** Comprove o par RDS/EBS e a restauração isolada antes de liberar anexos reais. Execute a carga autorizada de RH-07.5 com prévia, conciliação e aprovação do DP/RH. Use os importadores versionados em `pulumi/voigt/scripts/odoo-hr-employees.*` e `odoo-hr-recruitment.*` para a parte que cobrem. Extensões para anexos devem usar chave estável por empresa/origem, registrar exceções e permitir reexecução. Nenhum CPF, nome de arquivo sensível, nome de candidato ou binário em logs e relatórios de execução.

## 6. Caminho B · Montar EFS como pasta nativa

### 6.1 Provisionamento da AWS

1. **Escolher o proprietário.** Identifique os recursos reais com `pulumi stack output`, tags, configuração do `eksctl` e APIs de EKS/EC2/EFS. Se o EFS já existir e estiver na VPC correta, adote por referência ou importe com um plano específico e identificação inequívoca. Se a stack Pulumi for de outra VPC ou contiver um EKS distinto, use componente/stack de storage que referencie IDs do ambiente ativo. O preview deve conter apenas mudanças esperadas de storage, IAM, rede e backup. Use `./scripts/deploy.sh validate` e `preview` no contexto correto para a parte declarada por esse projeto.
2. **Criar ou confirmar EFS Regional.** Ativar criptografia com KMS na criação, governar o acesso à chave, criar um mount target por AZ dos nós aptos e permitir TCP 2049 no SG de EFS apenas a partir do SG efetivo dos nós que fazem a montagem. Verificar saída, DNS, tabela de rotas e NACL quando aplicável. A regra atual do Pulumi referencia o SG do cluster, que precisa ser conferido contra os SGs reais da origem do tráfego NFS.
3. **Separar ambientes por Access Point.** Em `pulumi/voigt/src/index.ts` ou na stack responsável, criar um `aws.efs.AccessPoint` para cada ambiente. Configurar `posixUser` com UID/GID `10001:10001` e `rootDirectory` com caminho exclusivo, por exemplo `/odoo/hml`, e `creationInfo` proprietário `10001:10001` e permissões `0750`. Expor IDs de filesystem e Access Point para gerar o manifesto. Fixar no IaC proteção contra remoção acidental do filesystem. Manter KMS e política de backup independentes para ambientes que exigirem isolamento mais forte.
4. **Instalar o add-on EFS CSI gerenciado no EKS.** Consultar a versão compatível com o EKS efetivo. Criar identidade do controlador conforme padrão vigente, via Pod Identity (com agente) ou IRSA (com OIDC), com a política de operações do CSI indicada pela AWS. Separar as permissões de API do controlador das permissões para montar/escrever em NFS. Para a montagem IAM do plugin de nó, confirmar qual principal o mount helper realmente usa na versão implantada. Autorizar esse principal para `ClientMount` e `ClientWrite` no filesystem e Access Point corretos, exigir transporte seguro, restringir montagem pelos mount targets e evitar `ClientRootAccess`. Confirmar que o uso anônimo e o Access Point de outro ambiente são rejeitados. Cluster RBAC deve impedir que workloads sem autorização criem PVs ou montem o PVC.
5. **Integrar sem expor o armazenamento.** O Odoo continua sem credenciais de storage. Usar logs do CSI e auditoria CloudTrail das operações AWS e da autorização de montagem IAM. Arquivos abertos ou baixados são eventos de aplicação, e não há um log de download RH por arquivo no CloudTrail do EFS. Monitorar métricas CloudWatch de EFS/EBS, espaço do filesystem no pod, latência/erros de upload e jobs de backup. Criptografar destinos de log e fixar retenção. Se houver cópias em S3, bloquear acesso público, criptografar, aplicar política de acesso e retenção e auditar operações de objeto quando exigido.
6. **Verificar antes de migrar.** Confirme `efs-csi-node` pronto nos nós elegíveis e controlador saudável. Teste com pod de homologação UID/GID `10001`, criando e relendo arquivo em duas zonas, em sequência. Teste POSIX, modo TLS/IAM, permissões negativas e impacto no desempenho. A política de ciclo de vida de 30 dias do Pulumi pode ser avaliada após medir latência e custo de leitura no piloto. Compare EFS incluindo storage, throughput, tiers, transferência aplicável e backup, contra EBS gp3 e snapshots com o crescimento medido.

Fontes: [Add-on EFS CSI](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html) · [Access Points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html) · [Rede EFS](https://docs.aws.amazon.com/efs/latest/ug/network-access.html) · [IAM para NFS](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html).

### 6.2 PV/PVC fixos e Deployment

Adicionar um manifesto por ambiente no repositório de infraestrutura. Em homologação, substituir os IDs e confirmar o namespace. O valor de 20 GiB serve ao binding do K8s para EFS e não define quota por diretório. Este exemplo assume política IAM de montagem já preparada e testada.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: odoo-filestore-efs-hml
spec:
  capacity:
    storage: 20Gi
  volumeMode: Filesystem
  accessModes: [ReadWriteMany]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  claimRef:
    namespace: odoo-hml
    name: odoo-filestore-efs
  mountOptions: [tls, iam]
  csi:
    driver: efs.csi.aws.com
    volumeHandle: "fs-EXEMPLO::fsap-EXEMPLO"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-efs
  namespace: odoo-hml
spec:
  volumeName: odoo-filestore-efs-hml
  storageClassName: ""
  volumeMode: Filesystem
  accessModes: [ReadWriteMany]
  resources:
    requests:
      storage: 20Gi
```

No Deployment, conservar o contêiner, `securityContext`, nome lógico do volume e `mountPath: /var/lib/odoo`. Trocar apenas `persistentVolumeClaim.claimName` para o PVC EFS no manifesto gerenciado. Para essa troca mantenha uma réplica e faça a mudança com o Deployment em zero durante a janela para evitar escrita concorrente. Não alterar a classe do PVC EBS nem excluí-lo. Adaptar:

- `provisionar-odoo-eks-voigt.sh`: parametrizar backend e claim, gerar apenas os objetos do modo selecionado e impedir fallback silencioso para o disco do contêiner.
- `atualizar-odoo-eks-voigt.sh`: detectar driver pelo PV. Preservar validação `vol-…` e snapshots para EBS. Para EFS, validar IDs, Access Point e mounts, e usar o método de captura EFS registrado. Atualizar variáveis, smoke tests, registro de execução e procedimento de rollback antes do corte.
- Configurar proteção dos PVs e registrar namespace, backend, IDs de recursos, AZs, imagem por digest e identificação do par de backups como metadados operacionais.

Fonte: [Exemplo oficial do CSI com Access Point](https://github.com/kubernetes-sigs/aws-efs-csi-driver/tree/master/examples/kubernetes/access_points).

### 6.3 Migração e reversão

1. **Ensaiar com o mesmo digest em homologação.** Montar os dois PVCs em um Job temporário, EBS em `/origem` e EFS em `/destino`. Agendar em nó elegível na AZ do EBS. Usar imagem de operações aprovada com `rsync`, acesso de leitura à origem e escrita no destino sob UID/GID 10001. Origem e destino devem corresponder à raiz que o container vê em `/var/lib/odoo`.
2. **Congelar escritores.** Ativar manutenção, pausar jobs e integrações que gravam, reduzir o Deployment a zero e verificar o encerramento dos pods e workers. Obter o snapshot RDS e o snapshot EBS da mesma janela e registrar a identificação do par. Planejar duração incluindo a captura, validação e margem de rollback. Desativar a retomada automática até haver caminho claro para completar ou reverter.
3. **Copiar e conferir.** Com o Odoo parado, criar `/destino/filestore` com as permissões corretas. Executar, do Job ensaiado:

```bash
rsync -a --no-owner --no-group /origem/filestore/ /destino/filestore/
rsync -a --no-owner --no-group --checksum --dry-run --itemize-changes \
  /origem/filestore/ /destino/filestore/
```

   Usar destino previamente vazio ou reconciliado. Conferir contagem, bytes e checksums; a segunda execução deve apresentar ausência de diferenças relevantes entre origem e destino. Validar em leitura local todos os caminhos referenciados na base quando o volume permitir, ou conciliar os totais e usar uma amostra definida para checagem de conteúdo com prazo para varredura completa. Tabelas de evidência registram totais, não paths por candidato. Decidir antes sobre sessões. A migração padrão leva o filestore de todos os bancos autorizados daquele ambiente, e as sessões podem ser recriadas com novo login. Cache descartável pode ser regenerado. Se existirem outros dados relevantes no `data-dir`, inventariá-los antes de decidir se serão copiados.
4. **Virar e validar antes de reabrir.** Aplicar o novo claim e subir uma réplica com o mesmo digest. Verificar o path no pod e testar login, acesso autorizado a anexos existentes, negativas de acesso, upload/download de prova controlada e novo pod. Manter operações reais fechadas até a validação do destino e o registro do teste de recuperação.
5. **Reverter com consistência.** Antes de liberar escritas de negócio, pode-se voltar ao PVC antigo para o mesmo banco após descartar registros de teste ou reconciliá-los de forma controlada. Após escritas reais no EFS, congelar operações novamente. Para preservar as escritas, copiar e validar o filestore de volta antes de ligar ao mesmo banco, com origem do rollback protegida e uma janela própria. Se for necessário retornar ao ponto anterior, restaurar juntos banco e filestore daquele ponto e explicitar a perda desde o corte. Reter o EBS e snapshots pelo prazo de reversão definido. Registrar as evidências e os responsáveis pela decisão.

## 7. Backup, verificação e aceite

**Unidade de recuperação:** banco PostgreSQL + filestore + digest da imagem/addon + configuração de montagem. Uma captura independente de RDS e volume enquanto existem uploads pode restaurar linhas de anexo apontando para arquivos ausentes. Para a primeira virada, obter cópia coordenada com o app e demais escritores suspensos. Quando RDS, tamanho e permissões permitirem, avaliar o dump nativo do Odoo em ZIP com filestore em Job temporário e volume de destino separado e criptografado. Verificar sintaxe via `odoo-bin db dump --help` na imagem, a presença de filestore no ZIP e a restauração real. RDS PITR sozinho recupera apenas o banco.

- **EBS:** snapshots criptografados com identificação do mesmo lote do RDS. Configurar AWS Backup ou snapshot automatizado com verificação de execução e procedimento para reconstruir um volume e PV/PVC.
- **EFS:** AWS Backup com vault, plano, retenção e alertas. Para captura coordenada sob congelamento, não presumir que iniciar um job equivale a ter um recovery point concluído. Usar a janela até confirmação ou método consistente já ensaiado. Restaurar em EFS isolado ou seguir o diretório de recuperação documentado pela AWS e reconfigurar Access Point/PV/PVC para a rota de restauração. Validar a raiz, permissões e KMS no destino.
- **Ensaio:** restaurar RDS isolado e filestore da mesma captura, montar em outro namespace com a mesma identidade e iniciar o digest correspondente. Neutralizar e-mail, notificações e integrações nesse ambiente. Comparar contagens de anexos, ator e revisão dos documentos, arquivos por referência, checksums e matrizes de acesso. Medir tempo total e a idade do ponto recuperado. Validar com operação e RH/DP a periodicidade, RTO, RPO e retenção. Backups também contêm dados admissionais.
- **Monitoramento:** alertar sobre volume quase cheio, falhas de montagem, erro de E/S e jobs de backup sem sucesso. Para EFS acompanhar conexões, volume de I/O e a métrica de throughput apropriada ao modo. Para EBS observar latência e eventos de scheduling/multi-attach, além do espaço disponibilizado no filesystem. Em teste do Odoo, exigir download com bytes esperados, além de HTTP 200 no login.

| Cenário de aceite | Resultado verificável |
| --- | --- |
| Upload e reinício do pod | Usuário autorizado baixa o mesmo PDF sintético; bytes conferidos. |
| Acesso por papel e empresa | Outro perfil, outra empresa e visitante não obtêm o arquivo pela UI nem por rota direta. |
| Emissão | Revisão aprovada gera PDF rastreável. Campos faltantes e modelo pendente são rejeitados. Reenvio idempotente e reemissão controlada são distinguíveis. |
| Carga inicial | Prévia e execução apresentam totais conciliáveis por empresa, duplicidades tratadas, exceções revisadas e aprovação RH/DP, com anexos autorizados. |
| EBS/EFS indisponível | A aplicação não inicia usando storage efêmero em substituição. Os eventos do pod apontam o erro correto. |
| Restauração | Banco e filestore do mesmo ponto sobem em ambiente isolado, e anexos e permissões passam no ensaio dentro dos objetivos acordados. |

### Troubleshooting

| Sintoma | Verificação e correção |
| --- | --- |
| PVC fica em `Pending` | Em EBS com `WaitForFirstConsumer`, verificar pod, driver, permissões e zona elegível. Em EFS estático, conferir `volumeName`, `claimRef`, classe vazia e access modes nos dois objetos. |
| `FailedMount` ou timeout no EFS | Checar CSI no nó, DNS, mount target na AZ, SG/NACL e porta 2049. Se houver negação IAM, rever principal capturado e condições do Access Point e TLS. |
| `Permission denied` ao gravar | Confirmar UID/GID da imagem, identidade POSIX do Access Point, diretório raiz e modo. Em EBS, verificar proprietário efetivo, `fsGroup` e política de montagem. |
| EBS `Multi-Attach` ou afinidade de volume | Conferir se o pod antigo ainda está ligado ao volume e se há nó elegível na AZ. Em manutenção com uma réplica, orquestrar encerramento e detach antes de agendar em outro nó. |
| Anexo aparece na interface e falha no download | Checar autorização, `res_model/res_id`, banco ativo, `data-dir`, ramo `db_datas` ou `store_fname` e presença de bytes no volume montado. Verificar se banco e filestore pertencem ao mesmo backup. |
| HTTP 413 ou upload truncado | Conferir os limites do hop HTTP que rejeita a requisição, tempo de execução, memória, regras de tipo/limite e capacidade de storage. |
| PDF vazio ou layout quebrado | Verificar a renderização QWeb no mesmo digest do EKS, fontes, executor do PDF, idioma, empresa e acesso aos assets usados pelo relatório. |

Fontes: [Restauração do EFS no AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/restoring-efs.html) · [Parâmetros de dump e load do Odoo](https://www.odoo.com/documentation/19.0/developer/reference/cli.html).

## 8. Kanban RH-07 atualizado

A história e o épico estão em `In progress`. A visão vinculada foi conferida após incluir três tarefas. O texto da história foi corrigido para refletir os estados atuais e a ordem de entrega. Os três itens novos foram criados em `Not started` sem prazo ou atribuição presumidos.

| Cartão | Status | Sequência e aceite |
| --- | --- | --- |
| [RH-07.1 · Catalogar procedimentos, planilhas e formulários](https://app.notion.com/p/42bb3def3e7c8187891dcf2a69cc4245) | Done | Catálogo técnico entregue; a confirmação de vigência ficou em RH-07.4. |
| [RH-07.2 · Mapear tecnicamente a carga inicial](https://app.notion.com/p/42bb3def3e7c81e8af6ff2f5e8cba35c) | Done | Mapeamento e prévias registrados. O histórico cita 690 ocorrências e 656 perfis únicos na prévia de recrutamento. A aprovação da carga real ficou em RH-07.5. |
| [RH-07.4 · Confirmar acervo vigente e documentos por cargo](https://app.notion.com/p/436b3def3e7c81379f8fcc179afa061f) | Not started | Prioridade inicial em paralelo com RH-07.6. Usa RH-07.1 e RH-06.2. Finaliza com catálogo validado por RH/DP/Qualidade. |
| [RH-07.6 · Validar o filestore no EKS](https://app.notion.com/p/444b3def3e7c81e7877fd04cf108fef1) | Not started | Prioridade inicial. Comprovar persistência e formalizar decisão EBS/EFS. |
| [RH-07.3 · Automatizar emissão dos documentos aprovados](https://app.notion.com/p/42bb3def3e7c8144bd13c0fa5ec8dbb0) | Not started | Depende do catálogo aprovado e da validação de revisões RH-06. Usa o checklist de RH-04. Upload privado, geração, revisão, trilha e download validados. |
| [RH-07.7 · Preparar migração EFS, se aprovada](https://app.notion.com/p/444b3def3e7c811e9ed7d77bd3838988) | Not started | Condicionada à decisão RH-07.6. Ensaiar montagem, migração e reversão. |
| [RH-07.8 · Comprovar recuperação do banco e dos anexos](https://app.notion.com/p/444b3def3e7c81a98154fc921a5bedf5) | Not started | Após RH-07.6, no backend adotado. Repetir após RH-07.7 se houver mudança. |
| [RH-07.5 · Validar carga e anexos com RH/DP](https://app.notion.com/p/436b3def3e7c8135a9bdecd8bbb91a8d) | Not started | Finaliza após aprovação do acervo, prova de emissão, teste de acesso e evidência de restauro. |

**Pronto para encerrar RH-07** quando RH/DP aprovar o catálogo e a emissão no piloto, os lotes estiverem conciliados, o acesso estiver verificado em cada empresa, e a restauração reproduzir os documentos com a imagem e o backend adotados.

Fontes: [História RH-07](https://app.notion.com/p/42bb3def3e7c812f8e7bf87103675524) · [Épico Módulo RH](https://app.notion.com/p/3fab3def3e7c80aab31dd2a9d309f511) · [Visão da RH-07](https://app.notion.com/p/125b3def3e7c8213a85281ebac2a752f).

## 9. Referências do acervo e verificações pendentes

- **Kubernetes Best Practices** (Burns, Villalba, Strebel e Evenson). A discussão sobre ciclo de vida dos volumes embasa verificar a política de recuperação antes de alterar PVC ou provisionamento. [Livro no acervo](https://drive.google.com/file/d/1lAAlQe9oaagjyQeAj1pkhXlu2ovEJ0JV/view).
- **Site Reliability Engineering**, capítulo 26 (Beyer, Jones, Petoff e Murphy, eds.). A integridade pelo ponto de vista do usuário embasa o ensaio em que RH baixa o mesmo arquivo após uma restauração completa. [Livro no acervo](https://drive.google.com/file/d/14cZ7qz431D_hIA6YbSAIwtu7S5KXvgHr/view).
- **Validações de implantação.** Verificar criptografia no EC2, inventário EFS e propriedade da stack, volume consumido, digest de implantação, perfis de RH/DP, catálogo vigente, orçamento, RPO/RTO e retenção. As estimativas de capacidade e recuperação dependem dessas medições. Os comandos e manifestos são um roteiro de implementação e precisam passar por homologação. O trabalho desta análise atualizou o Notion e produziu o relatório.
