<script>
  import {onMount} from 'svelte';

    let todoItem = $state('');
    let todoList = $state([]);
    let deadline = $state('');
    let storedList;

    onMount(() => {
        storedList = localStorage.getItem('storedList');
        if (storedList) {
        todoList = JSON.parse(storedList);
        }
    })

    function saveList() {
        return storedList = localStorage.setItem('storedList', JSON.stringify(todoList));
    }

    function addItem(event){
        //prevent form from destroying page
        event.preventDefault();

        if (!todoItem.trim()) {
        return;
        }

        //adding todoItem to todoList
        todoList = [...todoList, {
            text: todoItem,
            due: deadline,
            done: false
        }];

        //clearing value of todoItem
        todoItem = '';
        deadline = '';
        saveList();
    }
    //$inspect(todoList);
    function removeItem(index){
        todoList.splice(index,1);
        saveList();
    }

    // the google ai overview helped me finalize this list sorter
    let sortList = $derived(
    [...todoList].sort((a, b) => {
        if (!a.due) return 1;
        if (!b.due) return -1; // pushes the ones with no date to the end

        return new Date(a.due) - new Date(b.due); // pushes the earlier dates first
    })
);

</script>


<div class="todo-card">

<header>
    <div class="title-container">
        <div class="title-text">
            <p class="eyebrow">✦ NO MORE HORSIN' AROUND ✦</p>
            <h1>Get Er Done!</h1>
            <p class="subtitle">Get off yer arse and saddle up</p>
        </div>
        <img src="/horse.png" alt="Horse" class="horse" />
    </div>
</header>

<form onsubmit={addItem}>
    <div class="taskInput">
        <input type="text" name="todo-item" id="todo-item" bind:value={todoItem} placeholder="Add to yer list here"/>

        <!--googled if this feature existed and the google ai overview let me know about this feature-->
        <input type="date" name="todoDeadline" id="todoDeadline" bind:value={deadline}/>
    </div>
    <button type="submit" class="add-button">+ Add to the list</button>
</form>

<section class="todo-list">
    <div class="headers">
        <h2>To-Dos:</h2>
        <h2 class="dueH2">Due:</h2>
    </div>
    {#if todoList.length === 0}
    <p class="empty">There are no To-Dos for Today.</p>
    {:else}
    <ul>
        {#each sortList as item, index}
        <li>
            <label class="task">
            <input type="checkbox" bind:checked={item.done} onchange={saveList}/>
            <span class:done={item.done}>{item.text}</span>
            </label>
            <span class="deadline" class:done={item.done}>{item.due || 'No deadline'}</span>
            <button type="button" class="remove-button" onclick={() => removeItem(todoList.indexOf(item))} aria-label="Remove task" title="Remove task">✕</button>
        </li>
        {/each}
    </ul>
    {/if}
</section>

</div>