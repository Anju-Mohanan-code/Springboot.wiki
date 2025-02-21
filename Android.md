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


 2. **Test Suspend Function**

* you need to wrap your test code within the runTest block, which allows you to execute suspending functions directly inside your test and automatically handles any delays within the coroutine.
* making your tests faster.
* Call your suspend function within the runTest block and then assert the expected results within the same block. 

`    @Test

    fun `fetchData should return expected data`() = runTest { 

        val result = fetchData() // Call your suspend function

        assertEquals("Expected data", result) 

    } 
`

3. **mutableStateListOf()**

