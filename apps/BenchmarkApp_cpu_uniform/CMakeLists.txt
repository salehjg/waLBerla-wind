#  CPU benchmark of waLBerla-wind's uniform-grid app, one executable per variant (docs/notes8 of walberla-rvv-support).
#  main.cpp and LBMGeneration.py come from the AppGenerator (README.md says with which settings);
#  LBMGeneration.py then got the variant: <streaming pattern>_<instruction set>, e.g. pull_none, aa_rvv.lgcy,
#  aa_rvv.our1-vf-fma-pf128. Instruction set "none": no explicit vectors (the compiler may still auto-vectorize).
#  A suffix "+zvl" compiles the generated code with -mrvv-vector-bits=zvl too, as rvv.our2's always is.
#  Run: TurbineBenchmark_cpu_uniform_<variant> benchmark.prm

waLBerla_link_files_to_builddir( *.prm )
waLBerla_link_files_to_builddir( *.wd )

set( WIND_BENCHMARK_VARIANTS "pull_none;aa_none" CACHE STRING
     "Variants <streaming pattern>_<instruction set> of TurbineBenchmark_cpu_uniform" )

foreach( variant ${WIND_BENCHMARK_VARIANTS} )
    set( name TurbineBenchmark_cpu_uniform_${variant} )
    if( variant MATCHES "^pull_" )
        set( getter waLBerlaWind_MacroGetter.cpp waLBerlaWind_MacroGetter.h )
    else()
        set( getter waLBerlaWind_MacroGetter_EVEN.cpp waLBerlaWind_MacroGetter_EVEN.h
                    waLBerlaWind_MacroGetter_ODD.cpp waLBerlaWind_MacroGetter_ODD.h )
    endif()

    waLBerla_generate_target_from_python(
            NAME ${name}_Generation
            FILE LBMGeneration.py
            CODEGEN_CFG ${variant}
            OUT_FILES
            waLBerlaWind_KernelInfo.h
            waLBerlaWind_SweepCollection.cpp waLBerlaWind_SweepCollection.h
            waLBerlaWind_StorageSpecification.cpp waLBerlaWind_StorageSpecification.h
            waLBerlaWind_BoundaryCollection.h
            waLBerlaWind_NoSlip.cpp waLBerlaWind_NoSlip.h
            waLBerlaWind_FreeSlip.cpp waLBerlaWind_FreeSlip.h
            waLBerlaWind_WFB.cpp waLBerlaWind_WFB.h
            waLBerlaWind_UniformUBB.cpp waLBerlaWind_UniformUBB.h
            waLBerlaWind_LogLawUBB.cpp waLBerlaWind_LogLawUBB.h
            waLBerlaWind_Outflow.cpp waLBerlaWind_Outflow.h
            waLBerlaWind_DensityPackInfo.cpp waLBerlaWind_DensityPackInfo.h
            waLBerlaWind_VelocityPackInfo.cpp waLBerlaWind_VelocityPackInfo.h
            waLBerlaWind_PdfSetter.cpp waLBerlaWind_PdfSetter.h
            ${getter}
            FlowDriverCollection.h
            Drivers.h Drivers.cpp
    )
    if( variant MATCHES "_rvv[.]our2-|[+]zvl$" )
        # rvv.our2's fixed-size vector types (pystencils' rvv_our2.h) need it; only the generated code gets it, so
        # main.cpp, which sees the types only as declarations, is compiled as in every other variant. "+zvl": the
        # same flag for another backend, to see what the flag alone changes
        target_compile_options( ${name}_Generation PRIVATE -mrvv-vector-bits=zvl )
    endif()

    add_executable( ${name} main.cpp )
    target_link_libraries( ${name}
            PRIVATE walberla::core walberla::blockforest walberla::domain_decomposition walberla::field walberla::lbm
                    walberla::timeloop
                    ${name}_Generation
                    domain component turbine_topology force_model
                    wind_turbine_core
    )
endforeach()
