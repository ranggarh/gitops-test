//melihat generate metadata
oc kustomize ./base
oc kustomize overlays/staging
oc kustomize overlays/production

// apply metadata
oc apply -k overlays/staging