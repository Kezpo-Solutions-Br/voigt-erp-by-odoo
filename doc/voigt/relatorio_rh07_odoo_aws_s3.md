# RH-07 · Documentos admissionais no Odoo e armazenamento persistente na AWS

**Metalúrgica Voigt · Kezpo Solutions · 28/12/2026**  
**Escopo**: análise do código e da infraestrutura, desenho de implementação, plano de migração para Amazon S3 Files, recuperação e aceite.

## 1. Decisão · S3 como armazenamento dos anexos

**Usar Amazon S3 Files, ligado a um bucket S3 de uso geral, para montar o filestore em `/var/lib/odoo/filestore/odoo`.** O Odoo mantém `--data-dir=/var/lib/odoo`, os caminhos registrados em `store_fname` e a interface atual de upload e download. O PostgreSQL no RDS mantém os metadados. Os binários que o Odoo grava nesse filestore são exportados para o bucket. A entrada em produção depende de comprovar o comportamento do Odoo e o custo da montagem em homologação.

**A exportação para o bucket é assíncrona.** O S3 Files começa a exportar após 60 segundos sem escrita no arquivo, sujeito à fila e a falhas. O usuário pode baixar pelo Odoo antes que o objeto apareça no bucket. Para a virada e os backups, comprovar a exportação e a integridade em S3. Se o requisito for confirmar a existência do objeto no bucket antes de responder ao upload, esta montagem não oferece essa garantia. Um backend Odoo com escrita síncrona via API S3 exigiria um desenho separado e deixaria de usar o diretório como interface real do filestore.

| Opção | Papel no projeto | Implicação |
| --- | --- | --- |
| **S3 Standard + Amazon S3 Files + EFS CSI** | Destino escolhido. Montagem POSIX com Access Point e prefixo por ambiente. O nome do driver CSI é `efs.csi.aws.com`. | Custo inclui S3, armazenamento ativo, operações e sincronização do S3 Files, além de backup e eventuais custos de KMS e observabilidade. |
| **EBS gp3 + CSI** | Origem da migração e caminho de reversão enquanto a troca é validada. | O volume atual tem 20 GiB provisionados, `ReadWriteOnce`, afinidade em uma AZ e política de recuperação `Delete` observada. |
| **EFS Regional + CSI** | Referência para comparar custo e semântica de filesystem. | Um filesystem EFS independente não exporta automaticamente os binários para o bucket S3. O EFS declarado no Pulumi não é pré-requisito para S3 Files. |
| **Mountpoint for Amazon S3 + CSI** | Excluir deste desenho sobre bucket S3 de uso geral. | O Mountpoint não implementa a renomeação que o Odoo usa para publicar arquivos no diretório final em buckets de uso geral. `allow-overwrite` ou `allow-delete` não resolvem isso. |

Fontes: [S3 Files com EKS](https://docs.aws.amazon.com/eks/latest/userguide/s3files-csi.html) · [Sincronização e renomeação](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-synchronization.html) · [Limites do S3 Files](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-quotas.html) · [Semântica do Mountpoint](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md) · [Preços do S3](https://aws.amazon.com/s3/pricing/).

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

A imagem Voigt usa UID/GID `10001:10001` e inicia com `--data-dir=/var/lib/odoo`. Para o banco cujo nome efetivo seja `odoo`, o caminho dos binários é `/var/lib/odoo/filestore/odoo`. O volume também abriga as sessões em `/var/lib/odoo/sessions`. A persistência de anexos vale para todos os apps que usam o filestore daquela base. A separação entre Voigt e Gimetal na mesma base é responsabilidade do Odoo. Um filesystem escopado ao prefixo e seu Access Point isolam o ambiente, enquanto regras por empresa controlam acesso aos registros e anexos.

A troca de EBS para S3 Files conserva o caminho e os valores de `store_fname`. Já uma troca DB → file é uma migração global diferente. Inventariar ambos os tipos de armazenamento e deixar o conteúdo existente onde está até haver requisitos e plano aprovados. Evitar operações diretas de criação, renomeação ou limpeza de arquivos no filestore. Arquivos órfãos e anexos compartilhando o mesmo binário exigem que a limpeza siga o ciclo de vida do ORM.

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

## 5. Pré-checagem e orçamento do ambiente Voigt

1. **Identificar o ambiente de destino.** Confirmar perfil SSO, conta, região `us-east-2`, cluster `voigt-odoo`, VPC, sub-redes, grupos dos nós, digest e banco `odoo`. A região do bucket, filesystem e EKS deve coincidir. Na conta correta, verificar a presença de **S3 → File systems** em Ohio ou testar `aws s3files list-file-systems --region us-east-2` com AWS CLI que reconheça `s3files`. Validar a versão compatível do add-on antes de provisionar:

   ```bash
   aws sts get-caller-identity --profile "$VOIGT_PROFILE"
   aws eks describe-addon-versions --region us-east-2 \
     --profile "$VOIGT_PROFILE" --addon-name aws-efs-csi-driver \
     --kubernetes-version "$VOIGT_EKS_MINOR"
   kubectl --context "$VOIGT_KUBE_CONTEXT" -n odoo get deploy odoo
   kubectl --context "$VOIGT_KUBE_CONTEXT" -n odoo get pvc odoo-filestore
   ```

2. **Medir antes de trocar.** Registrar GB efetivamente usados por `filestore/odoo`, quantidade e distribuição de tamanhos dos objetos, leitura e crescimento mensal, versões, metadados e anexos `db_datas`. Separar `filestore/odoo`, outros bancos, sessões e dados auxiliares. Em vez de inferir o uso pelos 20 GiB do PVC, medir o diretório e usar contagens no banco sem expor dados pessoais. Confirmar requisitos de retenção, RPO e RTO com RH/DP.
3. **Proteger a origem.** Identificar o PV real e verificar sua política. No ambiente observado estava `Delete`. Planejar a adoção explícita de `Retain` no PV de origem e snapshot criptografado coordenado com o RDS. Alterar a classe de armazenamento não altera automaticamente a política de um PV já criado. Preservar o PVC de origem até finalizar a janela de reversão.
4. **Comparar custo total.** Usar custo incremental real em Ohio. S3 Standard cobra objetos ocupados, versões e requisições. S3 Files cobra armazenamento ativo e acessos de dados/metadados, inclusive importação/exportação. Somar backups, KMS conforme a escolha, logs e transferência aplicável. O EBS mantido para sessões ou reversão continua sendo cobrado. Renovar a comparação depois de planejar a retirada do volume de origem.
5. **Usar um limite econômico verificável.** Exemplo aritmético com taxas aproximadas em USD usadas como premissas, sem cotação da conta: EBS de 20 GiB × 0,08 = **US$ 1,60/mês de capacidade**. Com 10 GB em S3 Standard a 0,023 e 2 GB médios ativos no S3 Files a 0,30, a base de armazenamento é **US$ 0,83/mês**. Com 5 GB ativos, sobe para **US$ 1,73/mês**, antes de tráfego, chamadas, versões e backup. Durante a retenção do PVC, a base do primeiro exemplo fica em **US$ 2,43/mês** somando as duas capacidades. Use a calculadora e o Cost Explorer com tags e os preços da conta/região. Ative alertas de AWS Budgets para o piloto e confira o período de uso antes de contar com economia.
6. **Ajustar a retenção de cache somente com evidência.** Começar com S3 Standard para os anexos ativos e medir o cache de dados e metadados, especialmente para arquivos pequenos. Testar reduzir o período de cache ou o tamanho importado automaticamente se o perfil de acesso justificar. Evitar colocar anexos acessíveis pelo Odoo em classes Glacier que exigem restauração. Acompanhar custo de versões antigas e réplicas de backup conforme a retenção aprovada.

Fontes: [Preços EBS](https://aws.amazon.com/ebs/pricing/) · [Preços S3 e S3 Files](https://aws.amazon.com/s3/pricing/) · [Como o S3 Files é medido](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-metering.html) · [Boas práticas de S3 Files](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-best-practices.html).

## 6. Passo a passo · Montar Amazon S3 Files no filestore do Odoo

### 6.1 Provisionar bucket e filesystem

1. **Definir a propriedade no repositório de infraestrutura.** Em `voigt-infrastructure/pulumi/voigt`, adotar a conta/VPC do EKS existente. Use `config.example.yaml` e o fluxo `scripts/deploy.sh validate|preview`. Modele bucket, IAM, SG e configuração de implantação como código. Para filesystem, mount targets e Access Point, use recursos declarativos somente se o provider adotado os suportar. Se a versão do provider não os expuser, use o Console para o ensaio ou um script de AWS CLI idempotente, versionado e com estado e IDs explícitos para a implantação. No preview, interrompa se houver substituição do EKS, RDS ou PVC de origem. A declaração EFS antiga em `src/index.ts` deve ser inventariada separadamente antes de qualquer decisão de remoção.
2. **Criar um bucket privado de uso geral e um prefixo exclusivo por ambiente.** Por exemplo `s3://<bucket-privado>/prod/filestore/odoo/`, com um ambiente de homologação separado. Habilitar Block Public Access, Object Ownership com ACLs desativadas, versionamento, criptografia e TLS. SSE-S3 pode ser suficiente se aprovado pela política do cliente; para SSE-KMS, garantir permissões para as identidades de sincronização e leitura elegíveis e contabilizar chamadas e chaves. Aplicar retenção a versões não correntes após aprovação de RH/DP. O Odoo e o CSI devem acessar somente seus recursos autorizados.
3. **Criar o S3 Files.** No Console, entrar em S3 → File systems → Create file system, selecionar o bucket/prefixo, a VPC efetiva e o perfil de sincronização dedicado. Para repetir por CLI, usar um token estável por recurso e consultar o estado antes de criar. Exemplo de parâmetros:

   ```bash
   aws s3files create-file-system --region us-east-2 --profile "$VOIGT_PROFILE" \
     --bucket "arn:aws:s3:::$ODOO_BUCKET" --prefix "$ODOO_PREFIX" \
     --role-arn "$ODOO_SYNC_ROLE_ARN" --client-token "$ODOO_FS_TOKEN"
   ```

   `ODOO_PREFIX` termina em `/` e deve apontar diretamente para o prefixo do banco, por exemplo `prod/filestore/odoo/`. A raiz montada corresponderá a esse prefixo; assim, a chave de um binário é `prod/filestore/odoo/<pasta>/<hash>` e não inclui um segundo `filestore/odoo`. A role do serviço precisa das permissões de sincronização definidas pela AWS para o bucket e prefixo, incluindo permissões necessárias para integrar notificações conforme o fluxo escolhido. Conferir que as notificações existentes continuam operando. Evitar escrita externa no prefixo ativo, inclusive sincronizações periódicas com `--delete`. S3 Files resolve mudanças concorrentes por regras próprias e pode mover arquivos em conflito para recuperação.
4. **Criar ou confirmar os mount targets.** Um por AZ em que o pod possa executar, na mesma VPC do cluster. Permitir TCP 2049 no SG dos mount targets a partir dos SGs efetivos dos nós e verificar DNS e conectividade. Evitar criar NAT só para a montagem em VPC. Conferir a AZ do EBS de origem para o Job que monta os dois PVCs.
5. **Criar um Access Point para a raiz do prefixo.** Configurar `Path=/` e `Uid=10001,Gid=10001` e confirmar acesso e permissões da raiz usando o mesmo UID/GID da imagem Odoo. Ajustar propriedades POSIX pelo filesystem autorizado, se a raiz já existir com outro dono. `CreationInfo` só se aplica a diretórios ausentes e não corrige uma raiz importada. Exemplo:

   ```bash
   aws s3files create-access-point --region us-east-2 --profile "$VOIGT_PROFILE" \
     --file-system-id "$ODOO_S3FS_ID" --root-directory 'Path=/' \
     --posix-user 'Uid=10001,Gid=10001' --client-token "$ODOO_AP_TOKEN"
   ```

6. **Instalar ou adaptar o add-on `aws-efs-csi-driver` 3.0.0 ou superior**, em versão suportada pelo Kubernetes efetivo. Confirmar a propriedade do objeto `CSIDriver` existente antes de instalar. Preferir EKS Pod Identity se já adotado ou seguir o padrão de IRSA local. Separar `efs-csi-controller-sa` de `efs-csi-node-sa`. A documentação AWS indica as políticas de controlador, cliente, streaming de leitura e logs. Ao restringi-las, manter as ações necessárias da versão do driver, validar a montagem e limitar os acessos ao filesystem/prefixo. Usar política do filesystem para restringir o principal efetivo e o Access Point. Confirmar as permissões requeridas para os mounts reais e evitar credenciais de bucket no pod Odoo. Conferir os pods do controlador e o DaemonSet pronto nos nós em que haverá Odoo. A montagem S3 Files exige IAM e TLS e o EKS com Fargate não suporta essa integração.

Fontes: [Criar filesystem](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-file-systems-creating.html) · [Criar Access Point](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-access-points-creating.html) · [Rede e TLS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-networking.html) · [Identidades e CSI no EKS](https://docs.aws.amazon.com/eks/latest/userguide/s3files-csi.html).

### 6.2 Criar PV/PVC e montar somente o filestore do banco

Exemplo de provisionamento estático. Substitua os IDs e o namespace de homologação conforme o ambiente. A capacidade declarada é usada no binding do Kubernetes e não estabelece quota no bucket. O prefixo `s3files:` e o separador `::` no handle apontam para a raiz do Access Point.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: odoo-filestore-s3files-hml
spec:
  capacity:
    storage: 20Gi
  volumeMode: Filesystem
  accessModes: [ReadWriteMany]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  claimRef:
    namespace: odoo-hml
    name: odoo-filestore-s3files
  csi:
    driver: efs.csi.aws.com
    volumeHandle: "s3files:fs-EXEMPLO::fsap-EXEMPLO"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-s3files
  namespace: odoo-hml
spec:
  volumeName: odoo-filestore-s3files-hml
  storageClassName: ""
  volumeMode: Filesystem
  accessModes: [ReadWriteMany]
  resources:
    requests:
      storage: 20Gi
```

Em `pulumi/voigt/scripts/provisionar-odoo-eks-voigt.sh`, ou no manifesto gerenciado para o Deployment existente, **acrescentar um mount direto** no diretório do banco. Mesclar com a lista existente de mounts e volumes. Manter o mount pai `/var/lib/odoo` no EBS durante a janela de reversão. Pré-criar ou confirmar o diretório de destino no volume pai com a identidade do processo. Validar em homologação que o volume filho está efetivamente montado com `/proc/self/mountinfo` ou `mountpoint`, incluindo após recriar o pod. O mount filho encobre os dados antigos enquanto está ativo. Aquelas cópias ficam disponíveis no EBS para a reversão.

```yaml
# Fragmento do Deployment. Mesclar no spec.template.spec existente.
containers:
  - name: odoo
    volumeMounts:
      - name: filestore
        mountPath: /var/lib/odoo
      - name: filestore-odoo-s3
        mountPath: /var/lib/odoo/filestore/odoo
volumes:
  - name: filestore
    persistentVolumeClaim:
      claimName: odoo-filestore
  - name: filestore-odoo-s3
    persistentVolumeClaim:
      claimName: odoo-filestore-s3files
```

- **Odoo:** manter imagem, UID/GID, `data-dir` e configuração `file`. Não duplicar o mecanismo com um plug-in de escrita direta S3. Inventariar registros `db_datas` que ainda guardem binários. Se houver e o requisito abranger todos os binários, planejar uma migração administrativa por ORM em janela separada, com prévia, pares de backup e validação. PostgreSQL, sessões, código, logs e filestores de outros bancos têm ciclo de vida separado.
- **Rotinas de deploy:** adaptar `atualizar-odoo-eks-voigt.sh` para verificar o mount do banco via Deployment e distinguir `ebs.csi.aws.com`/handle `vol-…` de `efs.csi.aws.com`/handle `s3files:…`. Fazer cada ramo usar o método de backup correspondente. Preservar a verificação e os snapshots EBS para o modo antigo. Atualizar `provisionar-odoo-eks-voigt.sh` para escolher explicitamente o manifesto do backend e evitar que uma reexecução remova a montagem filha. Fazer o preflight ou a readiness falhar se a montagem esperada estiver ausente ou inacessível.
- **Após o aceite e a janela de reversão:** se o objetivo é retirar o custo do antigo gp3, avaliar substituir o volume pai por `emptyDir` para sessões/caches ou por um PVC menor, após inventário e teste. Sessões em `emptyDir` são perdidas na recriação do pod e podem exigir novo login, por isso acordar esse comportamento antes. Só desligar e limpar o EBS antigo após validar restauração e concluir a retenção do rollback.

Fonte: [Exemplo de Access Points S3 Files do CSI](https://github.com/kubernetes-sigs/aws-efs-csi-driver/tree/master/examples/kubernetes/s3files/access_points).

### 6.3 Ensaiar o contrato de arquivo do Odoo

1. Com o mesmo digest do deploy e um banco sintético, exercitar criação de diretórios, cópia de temporário, `chmod`, renomeação de arquivo, renomeação sobre destino existente, leitura e coleta de órfãos. O código 20.0 tenta hard link como otimização, mas nesse caminho cai na cópia ao receber `OSError`. S3 Files não suporta hard links. Confirmar especificamente o fallback e que os `os.replace` de publicação e de GC funcionam. Não considerar o teste de `touch` suficiente.
2. Testar upload de arquivo pequeno e do máximo permitido, downloads após recriar o pod, dois uploads simultâneos do mesmo conteúdo, upload interrompido/rollback, atualização e exclusão com GC, além de isolamento entre empresas. Testar latência na primeira leitura após esfriar o cache.
3. Verificar os dois lados. Após novas escritas, acompanhar `PendingExports`, `ExportFailures` e métricas de atraso no CloudWatch. Verificar objetos finais com `HeadObject` sob perfil de verificação limitado e baixar uma amostra para comparar hash com o original. Exemplo:

   ```bash
   aws s3api head-object --region us-east-2 --profile "$VOIGT_PROFILE" \
     --bucket "$ODOO_BUCKET" --key "$ODOO_PREFIX$RELATIVE_ATTACHMENT_PATH"
   ```

   Confirmar que o caminho relativo coincide com `store_fname`. Para a virada, reconciliar todos os caminhos referenciados com o inventário do bucket e hashes ou metadados suficientes para comprovar a cópia. ETag não equivale genericamente ao hash do Odoo. Uma métrica em zero ou ausente sozinha não confirma integridade. Investigar itens em conflito ou falha de exportação e impedir a virada até resolver.
4. Medir custo e latência em homologação, registrar o resultado em RH-07.6 e usar RH-07.7 para a migração. Se o custo exceder o limite ou o comportamento do filesystem não passar, manter o EBS em produção enquanto se resolve a causa. Um backend direto S3 pode ser estudado para reduzir custos, caso seja possível abrir mão da interface local de escrita.

### 6.4 Migrar os anexos existentes e preservar rollback

1. Executar o ensaio com a mesma estratégia em homologação. Para a migração, abrir janela de manutenção, bloquear upload e integrações, pausar jobs e workers e levar o Deployment a zero. Confirmar que não há escritores e obter o par snapshot RDS + snapshot EBS, identificando horário, digest e versões. Aguardar os pontos necessários para recuperação.
2. Criar Job temporário executado como `10001:10001` com o EBS de origem em `/origem` somente leitura e S3 Files em `/destino`. Agendar na AZ do PV antigo. A origem é **`/origem/filestore/odoo/`** e o destino é **`/destino/`**. Usar imagem de operações controlada com rsync. Evitar cópia redundante de sessões, arquivos de outros bancos e de um nível extra de diretório. Conferir o destino vazio ou documentar uma retomada idempotente.

   ```bash
   rsync -a --no-owner --no-group /origem/filestore/odoo/ /destino/
   rsync -a --no-owner --no-group --checksum --dry-run --itemize-changes \
     /origem/filestore/odoo/ /destino/
   ```

   Conferir diferença, bytes e contagens; considerar o custo da segunda leitura para volumes maiores. Se houver temporários ou entradas de GC na cópia, não apagar dados fora do ORM sem uma triagem aprovada. Esperar e comprovar a exportação para o bucket com a verificação da seção 6.3 e gerar evidência sem nomes de candidatos ou conteúdo de arquivos.
3. Aplicar a montagem filha, subir uma réplica com o mesmo digest e validar inicialização, ACLs e downloads já existentes. Testar upload sintético e confirmar presença no bucket, depois recriar o pod e refazer o download. Reter EBS e snapshots enquanto houver possibilidade de rollback. Liberar escritores reais só com o aceite.
4. **Rollback antes de gravações reais:** reconcilie os testes e remova a montagem filha do manifesto, voltando ao EBS com a cópia antiga. **Rollback após gravações reais:** congelar escritores, drenar/verificar exportações e reconciliar todos os anexos e deleções em um disco de recuperação antes de ligar o banco atual. Outra opção é restaurar o par RDS/EBS do ponto anterior, com perda de alterações medida e aprovada. Retirar a montagem após novos uploads sem reconciliar a origem deixa referências no banco apontando para arquivos ausentes no EBS antigo.

## 7. Backup, verificação e aceite

**Unidade de recuperação:** PostgreSQL + objetos do filestore exportados + identidade do backup, digest da imagem, versão do addon e configurações do bucket/filesystem/Access Point. O versionamento ajuda a proteger de sobrescrita e exclusão, mas um bucket versionado sozinho não define qual conjunto de versões corresponde ao banco.

1. **Montar uma captura coordenada.** Suspender escritores, confirmar que a fila exportou os arquivos finais sem falha e conferir o conjunto esperado a partir do banco. Capturar RDS e uma cópia verificável do prefixo por ponto de recuperação, com a referência exata da versão/identidade da cópia. Opção para o piloto: exportar o dump do banco e copiar o prefixo drenado para um prefixo de backup por execução em bucket protegido, com criptografia, acesso segregado e retenção. Com volumes maiores, avaliar backup gerenciado do S3 e restaurações, confirmando o escopo e a captura efetiva desejada. Preservar custos, hashes e estados do backup sem registrar dados admissionais em logs.
2. **Ensaiar uma restauração.** Restaurar RDS isolado e repor os objetos do mesmo ponto em bucket/prefixo de recuperação. Criar outro S3 Files/Access Point e novo PV/PVC, preservando o mesmo `store_fname`. Validar metadados POSIX, bytes e ACL do aplicativo a partir do mesmo digest. Neutralizar e-mail, notificações e integrações. Medir RPO/RTO a partir de upload, atraso de exportação, captura e tempo de restauração. Se usar ZIP nativo do Odoo, validar na imagem `odoo-bin db dump --help`, incluir o filestore e comprovar o `db load` em ambiente isolado. RDS PITR sozinho recupera apenas o banco.
3. **Monitorar custos e falhas.** Configurar CloudWatch para `PendingExports`, `ExportFailures`, latência/atraso de exportação conforme métricas disponíveis, conexões e uso do cache. Correlacionar erros CSI/Odoo, incidentes de backup e dados de cobrança por ambiente. Criptografar logs e aplicar retenção. Usar CloudTrail conforme exigência de eventos AWS e auditoria do Odoo para ações do RH. O histórico do bucket não substitui a trilha de autorização do aplicativo.

| Cenário de aceite | Resultado verificável |
| --- | --- |
| Montagem no caminho nativo | Pod realmente monta S3 Files em `/var/lib/odoo/filestore/odoo` e consegue gravar como `10001:10001`. |
| Upload, reinício e presença no S3 | Usuário autorizado baixa o mesmo PDF antes e depois do restart. O objeto final aparece no bucket após exportação e os bytes conferem. |
| Acesso por papel e empresa | Usuários sem permissão não obtêm o arquivo pela UI nem por rota direta. O bucket não é público. |
| Emissão | Revisão aprovada gera PDF rastreável. Campos faltantes e modelo pendente são rejeitados. Reenvio idempotente e reemissão distinguíveis. |
| Falha de filesystem ou sincronização | A falta de mount não resulta em gravação no storage anterior por fallback silencioso. Atraso e falha de exportação são detectados e impedem a confirmação do backup/corte. |
| Carga inicial | Prévia e execução apresentam totais conciliáveis por empresa, duplicidades tratadas e aprovação RH/DP. |
| Restauração | Banco e objetos do mesmo ponto são restaurados em ambiente isolado; anexos, acessos e tempo de recuperação passam no ensaio. |
| Custo | Projeção e medição incluem EBS remanescente, S3, S3 Files, requisições, versões, backup e demais itens contratados. O custo sustentado cabe no teto aprovado. |

### Troubleshooting

| Sintoma | Verificação e correção |
| --- | --- |
| PVC fica em `Pending` | PV e PVC precisam coincidir em classe, access mode, capacidade e nome; revisar `claimRef` e namespace. No Job de migração, checar também que o EBS é montável na AZ do nó. |
| `FailedMount` no S3 Files | Checar driver EFS CSI 3+, DaemonSet, IAM efetivo do nó/CSI, handle `s3files:…::…`, VPC, DNS, mount target e TCP 2049. |
| `Permission denied` ao gravar | Confirmar Access Point, UID/GID, dono e permissões reais da raiz. Validar policy do filesystem, permissões de banco/arquivo e, se aplicável, KMS. |
| Odoo baixa, mas o objeto não aparece no bucket | Conferir prefixo/chave, espera após a última escrita, fila, falhas, role de sincronização, políticas e KMS. Não dar o corte ou backup como concluído enquanto faltar objeto referenciado. |
| Arquivo aparece no bucket, mas falha no download | Checar ACL, `res_model`/`res_id`, banco ativo, correspondência do prefixo com `store_fname` e raiz montada. Investigar atualizações externas e conflitos. |
| `Multi-Attach` do EBS durante a cópia | Verificar encerramento do pod anterior e agendamento do Job em nó da AZ do EBS. |
| Anexo rejeitado ou PDF vazio | Checar limite HTTP, executor QWeb, fontes, acesso aos assets e revisão aprovada no mesmo digest da aplicação. |

Fontes: [AWS Backup para S3](https://docs.aws.amazon.com/aws-backup/latest/devguide/s3-backups.html) · [Métricas e sincronização do S3 Files](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-best-practices.html) · [Dump e load do Odoo](https://www.odoo.com/documentation/19.0/developer/reference/cli.html).

## 8. Kanban RH-07 · Vínculos e adaptação do plano

Na leitura do Notion, a história segue em execução e os três cartões de infraestrutura estavam vinculados com o template oficial da Voigt. A tabela registra os próximos passos para o desenho S3 Files. O título atual da RH-07.7 ainda menciona EFS. Use esse cartão como ponto de atualização do plano de migração para S3 Files ao alinhar o backlog.

| Cartão | Status | Sequência e aceite |
| --- | --- | --- |
| [RH-07.1 · Catalogar procedimentos, planilhas e formulários](https://app.notion.com/p/42bb3def3e7c8187891dcf2a69cc4245) | Done | Catálogo técnico entregue; a confirmação de vigência ficou em RH-07.4. |
| [RH-07.2 · Mapear tecnicamente a carga inicial](https://app.notion.com/p/42bb3def3e7c81e8af6ff2f5e8cba35c) | Done | Mapeamento e prévias registrados. O histórico cita 690 ocorrências e 656 perfis únicos na prévia de recrutamento. A aprovação da carga real ficou em RH-07.5. |
| [RH-07.4 · Confirmar acervo vigente e documentos por cargo](https://app.notion.com/p/436b3def3e7c81379f8fcc179afa061f) | Not started | Prioridade inicial em paralelo com RH-07.6. Usa RH-07.1 e RH-06.2. Finaliza com catálogo validado por RH/DP/Qualidade. |
| [RH-07.6 · Validar o filestore no EKS](https://app.notion.com/p/444b3def3e7c81d2af27c2980fe6bde3) | Not started | Prioridade inicial. Comprovar persistência no caminho nativo, exportação S3 e custo do piloto. |
| [RH-07.3 · Automatizar emissão dos documentos aprovados](https://app.notion.com/p/42bb3def3e7c8144bd13c0fa5ec8dbb0) | Not started | Depende do catálogo aprovado e da validação de revisões RH-06. Usa o checklist de RH-04. Upload privado, geração, revisão, trilha e download validados. |
| [RH-07.7 · Preparar migração EFS, se aprovada](https://app.notion.com/p/444b3def3e7c810db6dbf60246064db3) | Not started | Executar o roteiro S3 Files após homologação RH-07.6. Ensaiar cópia, exportação, virada e reversão. |
| [RH-07.8 · Comprovar recuperação do banco e dos anexos](https://app.notion.com/p/444b3def3e7c8114b1aef5263d486575) | Not started | Após RH-07.6, no backend adotado. Repetir após RH-07.7 se houver mudança. |
| [RH-07.5 · Validar carga e anexos com RH/DP](https://app.notion.com/p/436b3def3e7c8135a9bdecd8bbb91a8d) | Not started | Finaliza após aprovação do acervo, prova de emissão, teste de acesso e evidência de restauro. |

**Pronto para encerrar RH-07** quando RH/DP aprovar o catálogo e a emissão no piloto, os lotes estiverem conciliados, o acesso estiver verificado em cada empresa, e a restauração reproduzir os documentos com a imagem e o backend adotados.

Fontes: [História RH-07](https://app.notion.com/p/42bb3def3e7c812f8e7bf87103675524) · [Épico Módulo RH](https://app.notion.com/p/3fab3def3e7c80aab31dd2a9d309f511) · [Visão da RH-07](https://app.notion.com/p/125b3def3e7c8213a85281ebac2a752f).

## 9. Referências do acervo e verificações pendentes

- **Kubernetes Best Practices** (Burns, Villalba, Strebel e Evenson). A discussão sobre ciclo de vida dos volumes embasa verificar a política de recuperação antes de alterar PVC ou provisionamento. [Livro no acervo](https://drive.google.com/file/d/1lAAlQe9oaagjyQeAj1pkhXlu2ovEJ0JV/view).
- **Site Reliability Engineering**, capítulo 26 (Beyer, Jones, Petoff e Murphy, eds.). A integridade pelo ponto de vista do usuário embasa o ensaio em que RH baixa o mesmo arquivo após uma restauração completa. [Livro no acervo](https://drive.google.com/file/d/14cZ7qz431D_hIA6YbSAIwtu7S5KXvgHr/view).
- **Infrastructure as Code** (Kief Morris), princípios de reprodutibilidade, mudanças pequenas e recuperação contínua. Aplicados na separação do provisionamento, da montagem, da migração e do rollback em passos versionados e ensaiáveis. [Livro no acervo](https://drive.google.com/file/d/13Q9IwP-WlRhGK9JSO2PRcPzERn89cqnz/view).
- **Validações de implantação.** Verificar criptografia no EC2, disponibilidade efetiva do S3 Files em Ohio, versão compatível do CSI e propriedade da stack, volume consumido, digest de implantação, perfis de RH/DP, catálogo vigente, orçamento, RPO/RTO e retenção. As estimativas de capacidade e recuperação dependem dessas medições. Os comandos e manifestos são um roteiro de implementação e precisam passar por homologação. A revisão documental consultou o relatório e ambos os checkouts locais. O AWS Core forneceu as referências técnicas. O AWS Context retornou acesso negado e as leituras pontuais de arquivos no conector GitHub retornaram 404; o código foi conferido nos checkouts. Este guia não provisionou recursos nem executou a migração.
