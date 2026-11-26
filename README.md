# AIS.chat Python Runner

## Project overview

AIS.chat Python Runner is a research and development prototype that adds browser-based Python execution to AIS.chat. This repository provides an ordered patch series. To reconstruct the application, obtain the FWU source separately and apply the patches to the specified base commit.

## Upstream and provenance

**Modified research edition of [FWU-DE/ais-chat](https://github.com/FWU-DE/ais-chat).** The upstream base is commit `c54ae7bbb4f24d1e0b779d622c77ad46e12a013e`. The series contains the original Python Runner development through 13 November 2026, followed by publication documentation. This patch edition was prepared on 26 November 2026 with privacy edits to two documents. The edits remove a specific local test account alias and its documented federal-state requirement from the patch history. The application, runtime, and test files are unchanged by these edits. The patch edition is prepared under the [GNU Affero General Public License, version 3](LICENSE).

## Features

- Users can run Python code blocks from assistant messages. Pyodide runs the code in a browser Web Worker with the Python standard library, NumPy for numerical calculations, and Matplotlib for visualization.
- The runner displays text, static PNG charts, and GIF animations, and offers PDF downloads. DOCX and XLSX export are outside this edition’s scope.
- The execution layer works independently of the language model and provider. The model can run on an external service. The runner displays Python output in the chat interface without automatically sending it back to the model.

The worker provides browser-based execution with limits on execution time and output size. It does not provide comprehensive isolation for arbitrary code. Network requests are possible through available browser or Pyodide APIs.

## Repository contents

- `patches/` contains the 75 ordered development steps, including the publication README change for the reconstructed application. The patches contain the changes, diff context, and where applicable excerpts of AGPL-licensed upstream code.
- `LICENSE` contains the full AGPL-3.0 license text.

The full AIS.chat application and the upstream Git object database are obtained separately from FWU.

## Reconstruction

Use a POSIX shell and Git with a committer name and email configured. Git uses this identity for the new local commits and preserves each patch’s original author record. To supply an identity without changing your Git configuration, set `GIT_COMMITTER_NAME` and `GIT_COMMITTER_EMAIL` in the shell that runs the block.

From the root of this patch repository, run the following block. It makes a fresh checkout in a temporary directory and uses a separate local branch. Keep any existing AIS.chat installation outside this procedure.

```sh
(
  set -eu
  export LC_ALL=C
  base=c54ae7bbb4f24d1e0b779d622c77ad46e12a013e
  expected_test_tree=696a156cfe15b15a7181f0d8dcdba84513c73bef
  expected_final_tree=cf50657ffca89bd9cedb8e7d05c46b64c1cbecbf
  patch_dir="$(pwd -P)/patches"
  set -- "$patch_dir"/[0-9][0-9][0-9][0-9]-*.patch
  if [ "$#" -ne 75 ] || [ ! -f "$1" ]; then
    printf '%s\n' 'Error: expected 75 numbered patch files.' >&2
    exit 1
  fi
  step=1
  for patch do
    prefix=$(printf '%04d' "$step")
    case "${patch##*/}" in
      "$prefix"-*.patch) ;;
      *) printf 'Error: expected patch %s.\n' "$prefix" >&2; exit 1 ;;
    esac
    step=$((step + 1))
  done

  scratch=$(mktemp -d "${TMPDIR:-/tmp}/aischat-python-runner.XXXXXX")
  printf 'Fresh AIS.chat checkout: %s\n' "$scratch/ais-chat"
  git -c core.hooksPath=/dev/null clone --no-checkout \
    https://github.com/FWU-DE/ais-chat.git "$scratch/ais-chat"
  cd "$scratch/ais-chat"
  git -c core.hooksPath=/dev/null switch --detach "$base"
  if [ "$(git rev-parse HEAD)" != "$base" ]; then
    printf '%s\n' 'Error: the FWU checkout is not at the specified base.' >&2
    exit 1
  fi
  git -c core.hooksPath=/dev/null switch -c reconstruction/python-runner
  status=$(git status --porcelain=v1 --untracked-files=all --ignored=matching)
  if [ -n "$status" ]; then
    printf '%s\n' 'Error: the new checkout contains changes or local files.' >&2
    exit 1
  fi
  git var GIT_COMMITTER_IDENT >/dev/null
  git -c core.hooksPath=/dev/null -c commit.gpgsign=false \
    am --keep --no-3way --no-gpg-sign --no-scissors --keep-cr \
    --whitespace=nowarn "$@"

  test_tree=$(git rev-parse 'HEAD^1^{tree}')
  final_tree=$(git rev-parse 'HEAD^{tree}')
  if [ "$test_tree" != "$expected_test_tree" ] ||
     [ "$final_tree" != "$expected_final_tree" ]; then
    printf 'Error: unexpected reconstruction trees.\nBefore README: %s\nFinal: %s\n' \
      "$test_tree" "$final_tree" >&2
    exit 1
  fi
  printf 'Verified trees.\nBefore README: %s\nFinal: %s\n' "$test_tree" "$final_tree"
)
```

If Git reports a patch error or either tree differs, treat the reconstruction as failed. The reconstructed commit hashes can vary with committer metadata. The verified Git tree IDs identify the file contents, paths, and modes.

## Running AIS.chat

In the reconstructed checkout, follow **Local Development (from source)** in its `README.md`. FWU’s prebuilt Docker images may omit the Python Runner. Use the reconstructed modified source for this research edition. Configure your own model provider credentials in your local development environment.

## Technical validation

The tests below were recorded on 26 November 2026 for the earlier tested tree `7f724c1824108ace32c0701a544907424457b1c2`.

| Test category | Passed | Failed | Filtered out |
|---|---:|---:|---:|
| Unit and component tests | 453 | 0 | 0 |
| Real Pyodide runtime under Node.js | 49 | 0 | 0 |
| PDF runtime integration | 19 | 0 | 7 |
| Total | 521 | 0 | 7 |

The recorded environment was macOS 27.2.1 on arm64, Node.js 24.21.0, pnpm 11.11.0, Vitest 5.0.0, Pyodide 314.0.7, CPython 3.14.2, NumPy 2.4.6, and Matplotlib 3.10.8.

The patch edition was independently reconstructed. A path-by-path Git tree comparison confirmed that the privacy edits changed only the two authorized documentation files. The application, runtime, and test code match the earlier tested files exactly. The seven PDF cases were outside the selected filter. The suite was not rerun for the documentation edits. No new Chromium end-to-end run was performed. The Chromium report dated 4 October 2026 is separate evidence for an earlier state whose commit was not recorded unambiguously.

## License

The FWU AIS.chat project is distributed under AGPL-3.0. This patch edition is prepared under the same license. Existing copyright and license notices are retained, and the reconstructed work is subject to the applicable AGPL-3.0 terms. Separately obtained dependencies retain their own licenses. This repository does not distribute prebuilt runtime bundles or Docker images. See [LICENSE](LICENSE) for the full license text.

## Citation

Cite **AIS.chat Python Runner**, the patch repository version or commit you used, and FWU base commit `c54ae7bbb4f24d1e0b779d622c77ad46e12a013e`. Identify this reconstructed patch edition by final Git tree `cf50657ffca89bd9cedb8e7d05c46b64c1cbecbf` and the documented software state before the publication README by tree `696a156cfe15b15a7181f0d8dcdba84513c73bef`. The technical validation was recorded on 26 November 2026.
