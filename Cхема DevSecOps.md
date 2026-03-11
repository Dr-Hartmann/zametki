```mermaid
graph LR
    subgraph "Цикл DevSecOps для Data Management System"
    
    %% Этапы цикла
    PLAN[1. Plan: Threat Modeling сущностей] --> CODE[2. Code: SAST & Secret Scanning]
    CODE --> BUILD[3. Build: SCA & Контейнеры]
    BUILD --> TEST[4. Test: Валидация схем БД & DAST]
    TEST --> RELEASE[5. Release: IaC Scanning]
    RELEASE --> DEPLOY[6. Deploy: Контроль доступа RBAC]
    DEPLOY --> MONITOR[7. Monitor: Аудит изменений метаданных]
    MONITOR --> PLAN
    
    %% Акценты на специфику ПО
    subgraph "Уровень Данных"
    TEST -.-> DB[(Безопасность БД)]
    DEPLOY -.-> ENTITY{Управление сущностями}
    end
    
    end

    %% Стилизация
    style PLAN fill:#f9f,stroke:#333,stroke-width:2px
    style TEST fill:#bbf,stroke:#333,stroke-width:2px
    style MONITOR fill:#bfb,stroke:#333,stroke-width:2p
```


Диаграмма ... : Нормальное взаимодействие, прерывание разработчиком, прерывание пользователем. На деле ...