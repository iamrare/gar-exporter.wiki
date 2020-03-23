```
cat > ga-secret.yaml <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: ga-secret
  namespace: no12-ops
type: Opaque
data:
  client_secrets.p12: $(cat client_secrets.p12 | base64 | tr -d '\n')
EOF
```