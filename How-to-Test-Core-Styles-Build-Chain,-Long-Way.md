## Steps

Confirm similar or identical build output for project(s) on **default** branch versus **the branch to test**.

> When checking out branches:\
> *__If__ branch has change to dependency or version of dependency, __then__ run `npm ci`.*

> When running commands:\
> *This document assumes the current working directory to be `/libs/core-styles`.*

0. <details><summary>Clean out any previous testing you may have done with these steps.</summary>

    ```bash
    git rm -rf dist-for-compare
    ```

1. <details><summary>Confirm CSS on <strong>default</strong> branch builds.</summary>

	Follow **default** branch's instructions to build.

  	</details>
2. <details><summary>Copy build output to new directory, and stage the change with Git.</summary>

    ```bash
    rm -rf dist-for-compare
    cp -r dist dist-for-compare
    git add dist-for-compare
    ```

    </details>
3. <details><summary>Confirm CSS on <strong>new</strong> branch builds.</summary>

	Follow __new__ branch's instructions to build.

  	</details>
4. <details><summary>Replace that copied old build output with new build output (do not stage).</summary>

    ```bash
    rm -rf dist-for-compare
    cp -r dist dist-for-compare
    ```

    </details>
5. <details><summary>Compare the build outputs via <code>git status</code>.</summary>

    ```bash
    git status
    ```

    </details>
6. <details><summary>Confirm you see <strong>only</strong> relevant staged changes.</summary>

    - (via `git status`) You _should_ see "Changes to be committed" for `dist-for-compare/`.
    - (via `git status`) You _may_ see "Changes not staged for commit" for `dist-for-compare/`.

    <br />The test instructions that led you to this document will clarify whether you should see "Changes not staged for commit" (represents build output change) and if so, what should have changed.

    </details>