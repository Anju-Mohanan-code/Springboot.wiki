**1. Combined Flow**

It wil iterate the loop atleast 3 times
here is the mock for that

`  val asnDetailListFlow = flow {
            emit(DataState.loading<ASNDetailList>())
            delay(10)
            emit(DataState.loading<ASNDetailList>())
            delay(10)
            emit(DataState.success(asnDetailList))
        }
        val ilpnflow = flow {
            emit(DataState.loading<String>())
            delay(10)
            emit(DataState.success("0"))
            delay(10)
            emit(DataState.success("0"))
        }`

* combined flow always execute in pairs
* 1st time : It will be in loading status 
* 2nd time : 1st will be completing . i.e, loading data and the 2nd one is not yet started
* 3rd time . 1st one is completed and the second once is loading data.

<img width="1243" alt="Screenshot 2025-02-14 at 3 36 45 PM" src="https://github.com/user-attachments/assets/6232ceac-713e-453c-be23-792681da15ba" />

**2. Test Suspend Function**

* you need to wrap your test code within the runTest block, which allows you to execute suspending functions directly inside your test and automatically handles any delays within the coroutine.
* making your tests faster.
* Call your suspend function within the runTest block and then assert the expected results within the same block. 

`    @Test

    fun `fetchData should return expected data`() = runTest { 

        val result = fetchData() // Call your suspend function

        assertEquals("Expected data", result) 

    } 
`

**3. mutableStateListOf()**
* mutable objects such as ArrayList, mutableLtOf() as state in compose will not give correct state data in your app 
* mutable objects that are not observable, such as **Arraylist, mutable data class** cannot be observed by Compose to trigger recomposition when they change.
* Instead of using mutable non-observable mutable objects, it is recommended to use State<List<T>> , immutable List()
* `In viewmodel class
private val _elements: MutableState<MutableList<Int>> = mutableStateOf(mutableListOf())
val elements: State<List<Int>> = _elements 
`

In the above code, the state is not observable, even though Mutable state is Observable , inside that we are using **mutableList** which is not observable. 

* To overcome above problem , we can use mutablestatelistOf

` In viewmodel class
private val _elements = mutableStateListOf<Int>()
val elements: List<Int> = _elements 
`
* The way State detects that an item changed is by comparing the previous instance of the value item to the new instance. Since you are reusing the same instance and merely changing its isChecked property, the old value and new value are identical so it doesn’t detect any change. For this reason, mutable classes are not suitable for using as the type for a State.
TO overcome this one we can update the value using **copy** keyword. such as,


`   fun updateStatus(todo: Todo, checked: Boolean = false) {
    val indexOfElement = todoData.indexOf(todo)
    if (indexOfElement == -1) return
    todoData[indexOfElement] = todo.copy(isChecked = checked)
 }`

_Reference : https://stackoverflow.com/questions/77899680/mutablestatelistof-is-not-updating-it-value-on-changing-it_


