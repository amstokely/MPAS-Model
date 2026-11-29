add_pfunit_ctest(mpas_pool_tests
        TEST_SOURCES test_pool_routines.pf
        LINK_LIBRARIES MPAS::framework
)