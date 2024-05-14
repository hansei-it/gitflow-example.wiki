Welcome to the gitflow-example wiki!

* 관련 로컬 저장소 파일은 **커밋 번호  [3f86e74]** 에 있습니다.(https://github.com/AdvancedTechnologyInc/lobby/blob/main/Etc/gitflow.zip)
* git 브랜치에는 여러가지 전략이 있습니다. 이중 회사의 프로젝트와 어울리고 가장 널리 사용되는 **gitflow 브랜치 전략** 에 대해 정리하고자 합니다.

## A. 가상의 프로젝트와 목표
### 1. 지금까지 개발한 프로젝트의 버전은 v1.0이며 지금부터 v1.0 버전 이후 **프로젝트 v2.0** 을 개발하고자합니다.
* 프로젝트 v2.0에서 개발하고자 하는 기능은 **총 7가지** 로 a~g까지입니다.
1. a 기능
1. b 기능
1. c 기능
1. d 기능
1. e 기능
1. f 기능
1. g 기능 

### 2. 위 7가지 기능의 개발 기간은 **총 3개월** 로 1개월씩 3단계의 iteration을 반복하여 개발하고자 합니다.
1. 해서 **첫 release 브랜치의 목표는 프로젝트 v1.3(a,b,c기능)** 이며 v1.3 완료 후 release 브랜치에 병합하고 Tag하고자 합니다.(1개월 목표)
2. 다음 **두 번째 목표의 프로젝트는 v1.5(d,e기능)** 이며 v1.5 완료 후 release 브랜치에 병합하고 Tag하고자 합니다.(1개월 목표)
3. 다음 **세 번째 목표의 프로젝트는 v2.0(f,g기능)** 이며 v2.0 완료 후 release 브랜치에 병합하고 테스트 완료 후 master 브랜치에 병합하고 Tag하고자 합니다.(1개월 목표)
* master 브랜치는 **목표 버전과 버그 수정 버전(hotfix)에 병합**을 통해서만 커밋이 생성됩니다.
* release 브랜치는 **목표 버전의 병합(develop)** 과 **테스트 후 버그 수정 버전** 에서 커밋이 생성됩니다. 
<img width="503" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/38fa6147-760c-49f4-aba8-d72394aa94de">

### 3. gitflow 브랜치 전략의 핵심
1. **master브랜치와 develop 브랜치** 2개는 핵심적인 브랜치이고 항상 존재합니다. 나머지는 부가적인 브랜치입니다.
2. **모든 개발은 develop 브랜치에서 진행** 되고 모든 개발 사항이 반영되어 있어야 합니다.
3. **master브랜치는 현 사용되는 배포 제품의 브랜치** 로 혹 버그가 발생되면 hotfix 브랜치로 수정 후에 다시 master와 develop 브랜치에 병합됩니다.
4. release 브랜치는 develop 브랜치에서 파생하여 각 단계의 목표를 향해 달립니다.
5. feature 브랜치는 develop 브랜치에서 파생하여 각각의 기능을 완료한 후 develop 브랜치에 병합됩니다.
6. release 브랜치의 기능은 완료한 상태이므로 수 많은 테스트를 거치며 버그를 수정하며 release 브랜치의 커밋 버전을 높입니다.
7. 해서 develop 브랜치가 가장 앞에 있고 다음이 release 브랜치, 다음이 master 브랜치로 master 브랜치는 실제 제품으로 가장 늦습니다.
8. 실제 개발에서는 각각의 브랜치 개발이 완료하면 **[hotfix, release, feature 브랜치는 삭제]** 하고 **[develop 브랜치와 master 브랜치만 유지]** 합니다. 

## B. gitflow 브랜치 연습
1. 현재 가상의 프로젝트 v1.0이 master 브랜치에 완료되어 있는 상태입니다.
<img width="572" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/3af15600-2ee5-460a-b2ae-37d2f5243a91">


2. master 브랜치에서 develop 브랜치를 생성하고 develop에서 feature/a 브랜치를 생성합니다. 그림처럼 develop 브랜치에서 간단한 수정 사항이나 공통된 개발 내용은 feature 브랜치 생성없이 바로 commit 버전을 올릴 수 있습니다.
<img width="524" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/c024cdd3-36be-4d26-909e-79f126871062">

3. develop 브랜치에서 파생한 feature/a 브랜치 기능이 완료되었습니다.
<img width="654" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/f5a68480-43d0-4902-8ee5-4f704156f1d5">

4. 이제 완료한 feature/a 브랜치를 develop 브랜치에 병합해야 합니다. 이때 **주의 할 점**은 develop 브랜치에서 feature/a 브랜치를 병합해야 하며 "fast-forward가 가능해도 새 커밋 생성"을 꼭 클릭하여 fast-forward를 진행하지 않고 develop 브랜치를 유지해야 합니다.(develop 브랜치는 항상 존재해야 하는 브랜치이므로)
<img width="683" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/9267c5c5-2620-44f9-a0ba-c4f6edcccb4e">

5. 병합이 완료되면 이런 브랜치 그래프가 만들어집니다.(완료 기능 닫힌 그래프)
<img width="770" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/62ff638f-4bf8-4556-921d-a4ad30506630">

6. 아직 v1.3버전의 목표인 b, c 기능이 별도의 feature/b, feature/c 브랜치로 개발되고 있습니다. 
<img width="630" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/d5dad47c-d800-453a-9b31-79030271299e">

7. c 기능이 완료하여 develop 브랜치로 이동하여 feature/c 브랜치를 develop 브랜치로 병합합니다. 이때도 "fast-forward가 가능해도 새 커밋 생성"을 꼭 클릭하여 fast-forward가 진행되지 않도록 합니다.(동일하게 완료 기능 닫힌 그래프를 만들어야...)
<img width="661" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/ddfd6bbc-ee2d-46fb-b107-2922270dff91">

8. b 기능도 완료되어 develop 브랜치로 이동하여 feature/b 브랜치를 develop 브랜치로 병합합니다.(동일하게 완료 기능 닫힌 그래프를 만들어야...) b 기능이 완료해서 병했지만 다시 수정하거나 변경사항이 만들어지면 다시 수정 후 병합하므로 아래와 같이 브랜치 그래프가 만들어집니다.
<img width="703" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/e816dd11-c927-4983-92ff-1e6812ea58e8">

9. 목표한 v1.3 버전의 기능 a, b, c이 완료되었으므로 release 브랜치로 이동하여 develop 브랜치를 병합합니다. 또 주요 release이므로 Tagv1.3을 표시합니다.
<img width="619" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/c22ac4a8-4b0f-4f13-bfe8-22cd783cf822">

10. 다음 목표인 v1.5 버전의 기능 d, e를 위해 develop 브랜치에서 feature/d, feature/e 기능의 브랜치를 파생하고 개발 완료하여 develop 브랜치에 병합합니다.
<img width="688" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/c794f7c0-361d-445b-ae98-9f828d01725e">

11. 목표 v1.5 기능이 완료되었으므로 release 브랜치에 develop브랜치를 병합하고 Tag v1.5를 표시합니다.
<img width="611" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/7ad0ea57-41ec-4b0d-9469-2adbb91bc1f2">

12. 목표 v2.0 기능 f, g가 모두 완성되어 develop브랜치에 feature/f, feature/g 브랜치를 병합하고 develop 브랜치를 release 브랜치에 병합합니다.
<img width="672" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/76bdd8d5-22c2-4927-b887-167547c71b7d">

13. release 브랜치에서는 제품 브랜치인 master에 병합되기 전에 수 많은 테스트를 수행하고 버그가 발견되면 수정하여 커밋을 높이게 됩니다.
<img width="638" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/5508ee1f-8bc3-4323-9da7-a4e2688648d7">

14. release 브랜치가 모두 버그가 수정되어 안정화되면 수정한 사항을 develop 브랜치에 반영하기 위해 병합합니다.
<img width="707" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/edc14568-ea2e-4aa6-b197-67322eb2c376">

15. release 브랜치가 안정화되면 master브랜치에 release 브랜치를 병합하고 제품 버전 Tag v2.0을 생성합니다.
<img width="647" alt="image" src="https://github.com/hansei-it/gitflow-example/assets/65518577/0a8e933d-8f8e-4244-86b8-00eca26f24b6">


16. 이후에도 develop 브랜치는 계속 개발되고 있을 것이고 master브랜치의 제품이 사용중에 버그가 발생된다면 hotfix 브랜치를 생성하고 수정 후에 develop브랜치와 master브랜치에 수정한 사항을 병합하여 반영합니다.













