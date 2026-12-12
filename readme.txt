//melihat generate metadata
oc kustomize ./base
oc kustomize overlays/staging
oc kustomize overlays/production
oc kustomize overlays/drc

// contoh object tambahan di base
// semua file resource demo ada langsung di direktori base

// apply metadata
oc apply -k overlays/staging

// nginx-demo dan mysql-demo ikut terpasang karena overlay memakai base.
// Secret dan password di atas hanya untuk uji coba; jangan gunakan di production.
// Data MySQL menggunakan emptyDir sehingga hilang saat Pod dibuat ulang.
// Overlay drc mengubah APP_ENV, DB_HOST, dan replicas nodejs menjadi 2.