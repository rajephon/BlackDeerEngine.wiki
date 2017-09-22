# XML Script

변동이 가능하여 간단하게 적어둡니다.

## Examples
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<stage value="1">
    <episode value="1">
        <place name="설원" character="">
            <scene no="1" isIntro="true">
                    <action name="페이드인" value="2"></action>
                    <action name="카메라애니메이션" value="메인카메라" value2="sample00"></action>
                    <action name="대화보이기"></action>
                    <action name="대화" value="메세지 출력1"></action>
                    <action name="대화" value="메세지 출력2"></action>
                    <action name="대화감추기"></action>
                    <action name="페이드아웃" value="2"></action>                    
            </scene>
        </place>
    </episode>
</stage>
```

## Structure
stage-episode-place-scene-action 5단계로 되어있습니다.

### action
동작의 최소단위입니다. 하나의 동작이 하나의 효과로 이루어져있습니다.

하나의 action이 끝나면 다음 action으로 넘어가거나 사용자의 입력을 기다리기도 합니다.

e.g. 페이드인, 페이드아웃, 카메라애니메이션, 등

### scene
action의 묶음입니다. intro로 설정하여 특정 장소에 들어올 때 바동적으로 실행되기도 하며, 특정 조건이 도달하면 실행하도록 할 수 있습니다.

scene을 실행하면 scene 내부의 action을 순차적으로 실행합니다.

### place
특정 장소에 대한 scene의 묶음입니다. 특정 스테이지의 에피소드에서 해당 장소에서 이루어지는 scene을 포함합니다.

### episode
하나의 주제에 대한 이야기 흐름을 포함합니다. 특정 주제에 대한 여러 장소에서 이루어지는 이야기들을 모두 포함합니다.

### stage
에피소드들을 묶은 특정 테마에 대한 총 집합체입니다.

 