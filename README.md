My ansible project

ansible/
├── inventory.ini
├── deploy.yml
├── roles/
│   ├── common/
│   │   └── tasks/main.yml
│   ├── backend/
│   │   ├── tasks/main.yml
│   │   ├── templates/backend.service.j2
│   │   └── templates/.env.j2
│   └── nginx/
│       ├── tasks/main.yml
│       └── templates/nginx.conf.j2