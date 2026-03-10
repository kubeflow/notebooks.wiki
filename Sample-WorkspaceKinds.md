## What is a WorkspaceKind?

TBA

## Sample WorkspaceKinds

We provide a few sample WorkspaceKind's to get you familar with how they work.

Please see the following links to download the current examples:

- [`WorkspaceKind/jupyterlab`](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/controller/manifests/kustomize/samples/jupyterlab_v1beta1_workspace.yaml) _(this sample has many in-line docstrings which explain how each field works)_
- [`WorkspaceKind/rstudio`](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/controller/manifests/kustomize/samples/rstudio_v1beta1_workspacekind.yaml)
- [`WorkspaceKind/codeserver`](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/controller/manifests/kustomize/samples/codeserver_v1beta1_workspacekind.yaml)

## Managing WorkspaceKinds - kubectl

> [!WARNING]
>
> We strongly recommend __against__ using GitOps to manage your WorkspaceKinds.
> This is because which updates are allowed depend on the current state of the cluster, which means your GitOps pipelines will often fail. We will provide API's and UI's to manage WorkspaceKinds in the full release of Notebooks v2.

For now, the easiset way to apply/update WorkspaceKinds is by using `kubectl`.

```bash
#
# TBA EXAMPLE
#
```

## Managing WorkspaceKinds - UI

To be able to use the WorkspaceKind UI to upload a WorkspaceKind, you need to have the appropriate RBAC bindings against your Kubeflow User (usually your email) in the cluster:

```yaml
#
# TBA EXAMPLE
#
```



