# How to Contribute

1. [Awesome-Womyn-Dev](https://github.com/XXIT-Official/Awesome-Womyn-Dev) 를 자신의 저장소로 **Fork** 합니다

2. fork 가 완료된 자신의 저장소를 로컬에 **clone** 합니다

   ```
   $ git clone [fork 한 자신의 저장소 url]
   ```

   

3. Upstream 저장소 지정하기

   클론한 자신의 저장소에서 upstream 저장소를 xxit-official/Awesome-Womyn-Dev로 지정합니다

   - 지정전에 remote 저장소 확인하기

     ```
     $ git remote -v
     ```

     origin 저장소로 자신의 저장소 위치만 나옵니다

   - upstream 지정하기

     ```
     $ git remote add upstream https://github.com/XXIT-Official/Awesome-Womyn-Dev.git
     
     // 잘 지정되었는지 확인하기
     $ git remote -v
     ```

     upstream 저장소가 지정된걸 확인할 수 있습니다.

4. branch 생성

   master 브랜치가 아닌 개별 브랜치에 작업 사항을 반영해주세요.

   생성방법

   ```
   $git checkout -b [자신만의 브랜치 이름]
   ```

   

5. 생성한 branch 에 작업사항 반영

   작업이 완료되면 add, commit, push를 통해 작업 사항이 반영된 브랜치를 자신의 저장소로 올려주세요

   ```
   $ git push origin [자신만의 브랜치 이름]
   ```

6. Pull Request 보내기

   ⚠️ 주의 : **upstream → 자신의 브랜치** 꼭 확인해주세요

   